First things first, you will need an OPNsense setup already running and configured. I have already had mine running for some time now. 

Navigate to System -> Firmware -> Plugins.

Install the "**_os-wireguard_**" plugin.  

Once wireguard is installed navigate to VPN -> WireGuard -> Endpoints. 

In the endpoint section click on the + to create an end point. 
Name the endpoint whatever you would like, I named mine Mullvad_ATL since I am using the Atlanta Mullvad server. 
You can find the Mullvad server list [here.](https://mullvad.net/en/servers/)