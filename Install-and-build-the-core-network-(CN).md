A Core Network (CN) typically consists of various network elements, Home Subscriber Server (HSS), Serving Gateway (SGW), Packet Data Network Gateway (PGW), and Policy and Charging Rules Function (PCRF), among others. These network elements work together to provide different functions, such as routing and switching of voice and data traffic, authentication and authorization of users, management of subscriber profiles, policy control and charging, and many others.

The CN is a critical component of mobile networks, and its architecture and functionality can vary depending on the type of network technology used. For example, in a 4G LTE network, the CN uses an IP-based architecture, while in a 5G network, the CN is based on a service-based architecture (SBA) that is designed to be more flexible and scalable.
[Install OAI-CN](https://github.com/SantiagoBH/5G-NSA-Network-with-Mosaic5g/wiki/Install-and-Build-CN#install-oai-cn)

A network 4G has HSS (Home Subscriber Server Entity), MME (Mobility Management Entity), SPGWC and SPGWU.
```
# Install the OAI CN
cd mosaic5g/
./build_m5g -C v2

# Check if it has been successfully installed by searching oai-hss, oai-mme,oai-spgwc, and oai-spgwu in the output:
snap list
```
## Configure HSS
```
# We need to grant permissions:
sudo snap connect oai-hss:log-observe
sudo snap connect oai-hss:process-control
sudo snap connect oai-hss:network-control
sudo oai-hss.init
```
We're going to configure file hss_rel14, it is necesarry to verify if the Identity is matching "<hostname>.openair5G.eur".
```
sudo gedit $(oai-hss.conf-get)
```
The hss_rel14 file have the next information:
hss_rel14

## Configure MME
```
# We need to grant permissions:
sudo snap connect oai-mme:log-observe
sudo snap connect oai-mme:process-control
sudo snap connect oai-mme:network-control 
sudo oai-mme.init
```
We're going to configure file mme.conf, it is necesarry to verify GUMMEI_LIST and TAI_LIST to match your desired PLMN configuration in this case it was left by default with an MCC of 208 and an MNC of 95. Also, It must be verified that the HSS_HOSTNAME matches the hostname of the computer and the NETWORK_INTERFACES section, change the ip addresses to match your network configuration.
```
sudo gedit $(sudo oai-mme.conf-get)
```
The mme.conf file have the next information:
mme.conf

[Configure SPGWC and SPGWU](https://github.com/SantiagoBH/5G-NSA-Network-with-Mosaic5g/wiki/Install-and-Build-CN#configure-spgwc-and-spgwu)
```
# we need to grant permissions:
sudo snap connect oai-spgwc:log-observe
sudo snap connect oai-spgwc:process-control
sudo snap connect oai-spgwu:process-control 
sudo snap connect oai-spgwu:network-control 
sudo snap connect oai-spgwu:firewall-control 
sudo snap connect oai-spgwu:log-observe
sudo oai-spgwc.init
sudo oai-spgwu.init
```
We're going to configure file spgwc.conf and spgwu.conf, check the networking configuration in INTERFACES. Also, in the spgwc.conf file is necessary to change the DNS to that of your service provider, to know your DNS use the command nmcli dev show | grep DNS. Moreover, in spgwu.conf file in the SGi section, in the INTERFACE_NAME subpoint, you must enter the name of the interface that is being used to connect to the Internet, to know the name of the interface use the command ifconfig.
```
sudo gedit $(sudo oai-spgwc.conf-get)
sudo gedit $(sudo oai-spgwu.conf-get)
```
The spgwc.conf and spgwu.conf file have the next information:
spgwc.conf
spgwu.conf

Moreover, It must be verified that the Firewall is activated, since if it is deactivated, it can generate an error when trying to access the internet from the mobile device.
```
sudo ufw enable 
sudo ufw status
```
[Add a UE](https://github.com/SantiagoBH/5G-NSA-Network-with-Mosaic5g/wiki/Install-and-Build-CN#add-a-ue)

There are a number of commands in oai-hss to manage the Cassandra DB.
```
oai-hss.help
oai-hss.add-users -h
oai-hss.dump-users -h
```
In order to add/modify the 10 default users and update their APN.
```
oai-hss.add-users -I208950000000001-208950000000010 -a oai.openair5G.eur
```
[Start CN](https://github.com/SantiagoBH/5G-NSA-Network-with-Mosaic5g/wiki/Install-and-Build-CN#start-cn)

If everything is configured correctly, HSS, MME and SPGW can be launched with a single command:
```
sudo oai-hss    
sudo oai-mme    
sudo oai-spgwc  
sudo oai-spgwu
```