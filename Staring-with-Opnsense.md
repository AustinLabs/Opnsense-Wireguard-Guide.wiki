First things first, you will need an OPNsense setup already running and configured. I have already had mine running for some time now. 

# Installing The Plugin
Navigate to System -> Firmware -> Plugins.

Install the "**_os-wireguard_**" plugin.  

# Configuring the endpoint
Once wireguard is installed navigate to VPN -> WireGuard -> Endpoints. 

In the endpoint section click on the + to create an end point. 
Name the endpoint whatever you would like, I named mine Mullvad_ATL since I am using the Atlanta Mullvad server. 
You can find the Mullvad server list [here.](https://mullvad.net/en/servers/)
Navigate to the server list and select the server you wish to use. I chose a server in Atlanta since my StarLink dish is using a POP in Atlanta.

 Example Mullvad server config: 
 ![Mullvad Atlanta server](https://imgur.com/dac18lG) 

In the public key section of the endpoint config add the Mullvad server you have selected's public key. 
Shared secret key, keep this empty. 
Allowed IP's: Add "0.0.0.0/0" and the IP address of your mullvad tunnel. 
To get the IP address of your Mullvad Tunnel run the following command: 
> "**_curl -sSL https://api.mullvad.net/wg/ -d account=[mullvad-account-number] --data-urlencode pubkey=[mullvad-public-key]_**" 

Input your account number with mullvad and the server you have selected's public key. 
In the Endpoint Address section add the Public IPV4 of the Mullvad server you selected. 
Endpoint Port: 51820
Keep alive: 20

Save your endpoint, you have now successfully created a WireGuard Endpoint

# Wireguard Local Config
Navigate to the VPN -> Wireguard -> Local and click + to create a local config. 
Enable the advanced mode as it will be needed for this part. 
* Name: name it anything, I named mine "Mullvad_ATL" 
* Public key: leave empty
* Private key: leave empty
* Listen port: leave empty
* MTU: Leave empty
* DNS server: leave empty
* Tunnel Address: add your tunnel address ran from the command, add only the IPV4 address (I did not configure IPv6)
* Peers: Select the endpoint name, mine is "Mullvad_ATL" 
* Check disable Routes.
* Gateway: Add any ipv4 here, I used "1.2.3.4". 

# Enable WireGuard
Navigate to VPN -> WireGuard -> General
Click Enable WireGuard box. 


