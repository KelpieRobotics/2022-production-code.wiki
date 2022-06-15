1. Connect the laptop to the topside network switch.
2. Open Control Panel
3. Navigate to Network and Internet > View Network status and tasks
4. The panel on the leftward side of the screen will display an open “Change adapter settings” select this option ![](https://docs.kelpierobotics.com/network/topside-network-config/images/net-status.png)

5. Right Click the Network Adapter you are using and open Properties
6. Select “Internet Protocol Version 4 (TCP/IPv4) and click Properties ![](https://docs.kelpierobotics.com/network/topside-network-config/images/ethernet-properties.png)

7. Select Use the following IP address and fill the following fields
> 1. IP address 10.10.2.X with X being any no-conflicting integer between 50 and 100
> 2. Subnet mask: 255.255.255.0
> 3. Default gateway: 10.10.2.1
> 4. Preferred DNS server: 8.8.8.8 
![](https://docs.kelpierobotics.com/network/topside-network-config/images/ipv4-set.png)
8. Save the settings