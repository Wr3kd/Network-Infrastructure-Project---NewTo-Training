<h1> Tracer v7 Skills Assessment </h1>
<h2>Finished Files</h2>

![Diagram of the completed network topology](Screenshots/Shaun-Topology.png)

[Packet Tracer File](PKT-Files/Shaun-vB-Packettracer-ITE-SKILLS-file.pkt)

<h2>The Brief</h2>

<h3>Topology</h3>

![Diagram of the network topology](Screenshots/Topology.png)

<h3>Background / Scenario</h3>

In this activity, you will configure a wireless router and an access point to accept wireless clients and route IP packets. Furthermore, you will also update some of the default settings.

<h3>Required Resources</h3>

- A computer with a packet tracer application program installed.

<h3>Instructions</h3>

<h4>Task 1: Connect to a Wireless Router. [3]</h4>

<h5>Connect Admin to WR.</h5> 

1.  Connect **Admin pc** to the **GigabitEthernet 1** of WR using a straight-through Ethernet cable.

<h5>Configure Admin to use DHCP.</h5>

1) Enable DHCP on the Admin Pc.

<h5>Connect to the WR Web Interface.</h5> 

1) use **Web Browser** and IP address **192.168.0.1 to connect to WR Web Interface.** Use **admin** for both the username and password.

<h4>Task 2: Configure IP Addressing on WR [8]</h4>

<h5>a. Configure the Internet Port of WR.</h5>

1.  Use the following IP addressing information for the Internet interface:

     Internet IP Address: 209.165.100.1

     Subnet Mask: 255.255.255.252

     Default Gateway: 209.165.100.2

     DNS Server: 209.165.103.1

<h5>b. Change the internal Router IP and DHCP address range in WR.</h5> 

  1.  Configure the IP address 192.168.10.1 as the new **Router IP.**
  2.  Configure 255.255.255.0 as the subnet mask of the **Router IP.**
  3.  Configure the DHCP pool range of addresses to start at 192.168.10.20 to 192.168.10.200.
  4.  Add **209.165.103.1** as the DNS server with the DHCP settings.

<h4>Task 3: Configure the Wireless Settings [6]</h4>

<h5>Configure the WR SSID.</h5> 

 1.  Change **Network Name (SSID)** to **CiscoITE1** for only 2.4.
            2.  Change the **Standard Channel** to **10 - 2.457GHz**.

<h5>Configure wireless security settings.</h5> 

 1.  Configure **WPA2 Personal** for the Security Mode.
 
 2.  Configure **ITESkills123!** as the passphrase.

 3.  **Save settings and reconnect**

<h5>Connect the Wireless Clients.</h5> 

 1.  Connect **Laptop1** to the wireless network.
 2.  Connect **Laptop2** to the wireless network.

<h4>Task 4: Connect Wireless Clients to an Access Point. [5]</h4> 

<h5>Configure the Access Point.</h5> 

 1.  Connect **Port 0** of **AP** to **GigabitEthernet 3** of **WR** using a straight-through Ethernet cable.
 2.  Configure **CiscoITE2** as the SSID for the access point.
 3.  Configure authentication type **WPA2-PSK**
 4.  Configure **ITESkills123!** as the passphrase.

<h5>Connect the Wireless Clients.</h5> 

 1.  Connect **Laptop3** to the **Access Point** wirelessly.

<h4>Task 5: Connect a Client to WR using static addressing. [3]</h4> 

 1.  Connect **Staff pc** to the **GigabitEthernet 2** of WR using a straight-through Ethernet cable**.**
 2.  Use the following IP addressing information for the **Staff pc**:

     Internet IP Address: 192.168.10.10

     Subnet Mask: 255.255.255.0

     Default Gateway: 192.168.10.1

     DNS Server: 209.165.103.1

<h4>Task 6: Configure WR to support MAC filtering. [7]</h4> 

1) Enable MAC filtering.

2) Permit the Server0, all PCs and all Laptops on the topology to access wireless network.

<h4>Task 7: Configure WR for Single Port Forwarding [3]</h4> 

2.  a. Configure all web traffic coming from outside to be forwarded to the **Server0**.
3.  b. **Save Settings**

NB: Remember to save your settings on the **WR**

<h1>Troubleshooting Part 1</h1>
<h2>Provided File</h2>

![Troubleshooting 1 start](Screenshots/Troubleshooting1-start.png)

[Packet Tracer File](PKT-Files/Troubleshooting-Part-1.pkt)

<h2>Finished File</h2>

![Troubleshooting 1 Finished](Screenshots/Troubleshooting1-finished.png)

[Packet Tracer File](PKT-Files/Shaun-vB-Troubleshooting-Part-1.pkt)

<h1>Troubleshooting Part 2</h1>
<h2>Provided File</h2>

![Troubleshooting 2 start](Screenshots/Troubleshooting2-start.png)

[Packet Tracer File](PKT-Files/Troubleshooting-Part-2.pkt)

<h2>Finished File</h2>

![Troubleshooting 2 Finished](Screenshots/Troubleshooting2-finished.png)

[Packet Tracer File](PKT-Files/Shaun-vB-Troubleshooting-Part-2.pkt)

<h1>VLAN Configuration</h1>
<h2>Provided File</h2>

![VLAN Configuration Start](Screenshots/VLAN-Config-start.png)

[Packet Tracer File](PKT-Files/Shaun-vB-VLAN-Configurations.pkt)

<h2>Finished File</h2>

![VLAN Configuration Finished](Screenshots/VLAN-Config-finished.png)

[Packet Tracer File](PKT-Files/VLAN-Configurations.pkt)

<h1>Wired and Wireless Task</h1>
<h2>Provided File</h2>

![Wired and Wireless Task Start](Screenshots/Wired-and-wireless-start.png)

[Packet Tracer File](PKT-Files/Wired-and-Wireless-Task.pkt)

<h2>Finished File</h2>

![Wired and Wireless Task Finished](Screenshots/Wired-and-wireless-finished.png)

[Packet Tracer File](PKT-Files/Shaun-vB-Wired-and-Wireless-Task.pkt)

<h1>DHCP Relay Agent</h1>
<h2>Provided File</h2>

![DHCP Relay Agent Start](Screenshots/DHCP-Relay-Start.png)

[Packet Tracer File](PKT-Files/DHCP-Relay-Agent.pkt)

<h2>Finished File</h2>

![DHCP Relay Agent Finished](Screenshots/DHCP-Relay-Finished.png)

[Packet Tracer File](PKT-Files/Shaun-vB-DHCP-Relay-Agent.pkt)
