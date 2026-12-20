# net-esim-setup.service

nmcli radio 

Verify device management and state: Confirm your cellular interface is not listed as unmanaged and check whether it shows connected or disconnected[1]:

nmcli device status 

Inspect IP, routes, and DNS details: Check whether NetworkManager has assigned IP addresses, gateways, and DNS servers to the device[1]:

nmcli device show cdc-wdm nmcli connection show 

Check ModemManager state and bearer details: Inspect the modem's lock state, signal quality, and primary port with sudo mmcli -m 0[6][7], and check the negotiated IP/APN configuration in the bearer object with mmcli -b 1[8][9].

Verify the network interface and test connectivity: Make sure the WWAN interface (e.g., wwan0) is up (ifconfig wwan0 up if needed)[10], check its assigned address with ifconfig[5], and test traffic over that interface (for example, ping -6 -I wwan0 2600::)[11].

Clear stale SIM/eSIM profiles: If you switched SIMs or eSIM profiles, remove any old gsm profiles first (nmcli con followed by `sudo nmcli con delet



#!/bin/bash set -e # Power on SIM slot 1 via QMI qmicli -p -d /dev/cdc-wdm0 --uim-sim-power-on=1 # Set API token for esim-provision.sh export ESIM\_API\_TOKEN="your\_bearer\_token\_here" # Execute your provisioning or status check /path/to/esim-provision.sh 
list