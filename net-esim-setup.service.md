# net-esim-setup.service

nmcli radio 

Verify device management and state: Confirm your cellular interface is not listed as unmanaged and check whether it shows connected or disconnected[1]:

nmcli device status 

Inspect IP, routes, and DNS details: Check whether NetworkManager has assigned IP addresses, gateways, and DNS servers to the device[1]:

nmcli device show cdc-wdm nmcli connection show 

Check ModemManager state and bearer details: Inspect the modem's lock state, signal quality, and primary port with sudo mmcli -m 0[6][7], and check the negotiated IP/APN configuration in the bearer object with mmcli -b 1[8][9].

Verify the network interface and test connectivity: Make sure the WWAN interface (e.g., wwan0) is up (ifconfig wwan0 up if needed)[10], check its assigned address with ifconfig[5], and test traffic over that interface (for example, ping -6 -I wwan0 2600::)[11].

Clear stale SIM/eSIM profiles: If you switched SIMs or eSIM profiles, remove any old gsm profiles first (nmcli con followed by `sudo nmcli con delet


```
#!/bin/bash set -e # Power on SIM slot 1 via QMI qmicli -p -d /dev/cdc-wdm0 --uim-sim-power-on=1 # Set API token for esim-provision.sh export ESIM\_API\_TOKEN="your\_bearer\_token\_here" # Execute your provisioning or status check /path/to/esim-provision.sh 
list
```

```
#!/usr/bin/env bash
# ==============================================================================
# Script Name: /usr/local/bin/net-esim-setup.sh
# Description: Network readiness check and GSMA SGP.22 eSIM provisioning script
#              supporting lpac (AT/PC/SC) with Quectel AT command fallback.
# Usage:       sudo /usr/local/bin/net-esim-setup.sh \
#                [SM-DP+_ADDRESS] [MATCHING_ID] [APN]
# ==============================================================================
set -euo pipefail

# --- Configuration (overridable via environment variables or positional args) ---
SMDP_SERVER="${1:-${SMDP_SERVER:-}}"
MATCHING_ID="${2:-${MATCHING_ID:-}}"
APN="${3:-${APN:-globaldata}}"

MODEM_PORT="${MODEM_PORT:-/dev/ttyUSB2}"
MODEM_BAUD="${MODEM_BAUD:-115200}"
LPAC_APDU="${LPAC_APDU:-at}"
WAIT_NET_TIMEOUT="${WAIT_NET_TIMEOUT:-60}"
LOG_FILE="${LOG_FILE:-/var/log/net-esim-setup.log}"

# --- Logging ---
log() {
  local level="$1"; shift
  local msg="[$(date +'%Y-%m-%d %H:%M:%S')] [${level}] $*"
  echo "${msg}" | tee -a "${LOG_FILE}" 2>/dev/null || echo "${msg}"
}

die() {
  log "ERROR" "$*" >&2
  exit 1
}

# --- Root & Argument Checks ---
if [[ "${EUID}" -ne 0 ]]; then
  die "This script must be run as root (use sudo)."
fi

if [[ -z "${SMDP_SERVER}" || -z "${MATCHING_ID}" ]]; then
  echo "Usage: sudo $0 <SM-DP+_ADDRESS> <MATCHING_ID> [APN]"
  echo "Example: sudo $0 smdp.gsma.com 04386-AGYFT-A74Y8-3F815 globaldata"
  exit 1
fi

# Strip accidental protocol prefixes from SM-DP+ address
SMDP_SERVER="${SMDP_SERVER#https://}"
SMDP_SERVER="${SMDP_SERVER#http://}"

if [[ ! -c "${MODEM_PORT}" ]]; then
  die "Modem serial port '${MODEM_PORT}' not found. Check USB enumeration (ls /dev/ttyUSB*)."
fi

# --- Step 1: Wait for WAN/Internet Connectivity (Required for SM-DP+ TLS) ---
wait_for_network() {
  log "INFO" "Checking internet connectivity to reach SM-DP+ server (${SMDP_SERVER})..."
  local elapsed=0
  while (( elapsed < WAIT_NET_TIMEOUT )); do
    if getent hosts "${SMDP_SERVER}" >/dev/null 2>&1; then
      log "INFO" "DNS resolution successful for ${SMDP_SERVER}."
      return 0
    fi
    sleep 2
    elapsed=$((elapsed + 2))
  done
  die "Timed out after ${WAIT_NET_TIMEOUT}s waiting to resolve ${SMDP_SERVER}. Ensure WAN/Wi-Fi is up."
}

# --- Step 2: Provision via lpac (Preferred SGP.22 Method) ---
provision_with_lpac() {
  export LPAC_APDU
  export LPAC_AT_PORT="${MODEM_PORT}"
  export LPAC_AT_BAUD="${MODEM_BAUD}"

  log "INFO" "Querying eUICC chip info via lpac..."
  lpac chip info || die "Failed to communicate with eUICC over ${MODEM_PORT}."

  log "INFO" "Downloading profile from SM-DP+ (${SMDP_SERVER})..."
  # Note: Pass -s and -m separately to avoid Bash '$$' expansion bugs
  lpac profile download -s "${SMDP_SERVER}" -m "${MATCHING_ID}"

  log "INFO" "Locating newly installed profile ICCID..."
  local target_iccid
  target_iccid="$(lpac profile list | grep -oE '[0-9]{19,20}' | tail -n 1 || true)"
  if [[ -z "${target_iccid}" ]]; then
    die "Could not detect an ICCID after download. Check 'lpac profile list' manually."
  fi

  log "INFO" "Enabling profile ICCID: ${target_iccid}..."
  lpac profile enable "${target_iccid}"

  log "INFO" "Flushing pending SM-DP+ notifications..."
  lpac notification process --all || log "WARN" "Notification flush returned non-zero status."
}

# --- Step 3: Fallback Provisioning via Quectel AT Commands ---
provision_with_at() {
  log "INFO" "lpac not found. Falling back to Quectel AT provisioning on ${MODEM_PORT}..."
  stty -F "${MODEM_PORT}" "${MODEM_BAUD}" raw -echo -echoe -echok
  exec 3<>"${MODEM_PORT}"

  send_at() {
    local cmd="$1"
    local timeout="${2:-5}"
    log "INFO" "AT > ${cmd}"
    printf '%s\r\n' "${cmd}" >&3
    while IFS= read -t "${timeout}" -r -u 3 line; do
      line="${line%$'\r'}"
      [[ -z "${line}" ]] && continue
      log "INFO" "AT < ${line}"
      if [[ "${line}" =~ ^(OK|ERROR|\+CME\ ERROR:|\+CMS\ ERROR:) ]]; then
        break
      fi
    done
  }

  send_at 'AT' 3
  send_at 'AT+CFUN=1' 5
  send_at "AT+CGDCONT=1,\"IPV4V6\",\"${APN}\"" 5
  send_at "AT+QESIM=\"def_svr_addr\",\"${SMDP_SERVER}\"" 5
  send_at "AT+QESIM=\"matching_id\",\"${MATCHING_ID}\"" 5
  send_at 'AT+QESIM="download"' 30

  exec 3>&-
  exec 3<&-
}

# --- Main Execution ---
log "INFO" "Starting net-esim-setup.sh (SM-DP+: ${SMDP_SERVER}, APN: ${APN})"
wait_for_network

if command -v lpac >/dev/null 2>&1; then
  provision_with_lpac
else
  provision_with_at
fi

log "INFO" "eSIM setup sequence completed successfully."
```
