# Welcome to the Tech-Journal wiki!
Thanks for visiting my tech journal! On this wiki I document my labs and writings for computing courses at Champlain College. Disclosure: I am not an expert in these fields (yet), and this page only echos the assignments I have submitted.

## SYS-140 Labs
### Lab 0
In this lab, I added a VPN to my windows desktop, and used windows RDP to connect to the SKIFF workstation assigned to me.

### Lab 1
In this lab, I explored the binary (base 2), decimal (base 10), and hexadecimal (base 16) number systems. I also used ASCII and EBCIDEC tables to translate text strings into number systems. 

### Lab 2
In this lab, I looked at mobile phone processors, such as that in the iPhone XR and the Razer Phone 2. I also explored Intel i5, i7, and i9 processors, along with an AMD processor. AMD.com and intel.com both helped.

### Lab 3
In this lab, I go into the command prompt utilizing Volatility to inspect memory dumps. I used the command **vol.exe -f xp-laptop-2005-07-04-1430.img hashdump** to print the hashes of passwords to user accounts. The only problem I had was that I was making typos in the command line, so I should double check what I write after I type a command, especially long ones.

### Lab 4
In this lab, I got to look at multiple hard drives, both hard disk and solid state. One website that helped me was newegg.com, as they had good descriptions and prices. We also got to learn about something I had never heard about, network attached storage (NAS) and storage area networks (SANs).

### Lab 5
In this lab, we are allowed a soft $1,000 spending limit to build a PC. I specified mine that it would be able to stream and play video games. The parts in my list include a AMD CPU, liquid cooler, ASUS motherboard, 32 GB of RAM (2x16), 1 500GB SSD and 1 2TB HDD, GeForce RTX 2060 with 6MB of cache, an ATX case, a 750W PSU, and Windows 10 Home 64-bit. I found amazon.com, newegg.com, and walmart.com helpful.

### Lab 6
In this lab, we used different software provided by SisInternals. Specifically, we used the Process Explorer, Autoruns, and Disk Utilities programs. We learned that the difference between "Private Bytes" and "Working Set" 
What the difference between the "Private Bytes" and "Working Set" of a process is that private bytes are the bytes actually allocated to the program, the wroking set is non-paged private bytes and refers to the total physical memory. We learned you can open the command prompt in File Explorer by typing "cmd" into the path box. We ran the Disk Utilities program by using the command **du –c “c:\Program Files\*”**, where the -c handle prints the output in .csv format, and the -l handle allows us to see different level directories with their paths and sizes organized neatly. 

### Lab 7 
In this lab, we explored windows accessibility options. We used the Ease of Access menu in settings to apply different settings to our Windows machines. We changed text size by going to Ease of Access > Display > Make Text Bigger in the Settings app. In the Ease of Access menu, you can scroll down to "Color Filters" to apply a filter or high contrast. If you scroll down even further, you will find "Keyboard" where you can turn on Sticky Keys. In the top right of this window, you can click on "Language and keyboard settings" to add a new keyboard layout. 

### Lab 7b 
In this lab, we set up our own Linux virtual machine. I downloaded VMWare to achieve this. We downloaded an .iso file that we were able to link to the program so we all could have the same VM. 

### Lab 8a
In this lab I utilized some command line utilities such as **nslookup**, **ping**, and **tracert**. I used the **nslookup champlain.edu** command to find the IP address of the Champlain web server. I also used the **tracert 208.115.107.132** command to see the router hops a packet takes to get from my IP address to the Champlain web server. I used **ping 208.115.107.132** to verify I had connectivity to the webserver first. 

### Lab 8b
In this lab, we utilized the TCP-View and whois tools from SysInternals. I ran the TCP-View executable program and it began to show me all of the current connections the computer had established. It gave me information like, process name, the path to where the executable is, PID, remote address, bytes recieved, etc. To use the whois tool, I ran the **whois champlain.edu** command in the command prompt. This output information such as the administrative contact, technical contact, the primary name server, when the domain expires, etc. 


## SYS-140 Reading Journals
### Reading Journal Week 1
This week, we learned about the different number systems commonly used in computing. Binary (base 2) is comprised of 1s and 0s that is easily readable by computers. The base 10 system is what most of us are used to, and it is easy to compute with as a human. Hexadecimal (base 16) allows us to have 16 characters to represent data meaning we are able to represent many more values with less characters in hex.

### Reading Journal Week 2
This week we learned a lot about processors and motherboards, along with some basic learning of cache memory and chipsets. We also learned about the graphics processing unit (GPU) and different computer cooling solutions such as a fan and heatsink or liquid cooling.
 
### Reading Journal Week 3
This week we learned about memory. We learned how it is allocated to programs and that we can use the Task Manager to see statistics like which programs are utilizing the most memory or CPU resources.

### Reading Journal Week 4
This week, we learned about storage. We learned about hard disk drives (HDDs), solid state drives (SSDs), hybrid drives, and the different methods of fault tolerance, such as error checking. We also learned about RAID and how it can be used to provide information assurance through methods such as mirroring (RAID 1) or parity (RAID 5), or increase usability with striping (RAID 0).

### Reading Journal Week 5
This week, we learned a lot about different design environments, such as industrial, CAD, virtualization, thick and thin clients, etc, for computers and how this effects usability and troubleshooting. 

### Reading Journal Week 6
This week, we learned about the different administrative tools that can help you troubleshoot a computer. We learned about tools like the recovery console and the task manager, and a few troubleshooting commands like the **bootrec** command.

### Reading Journal Week 8
This week we learned all about input and output methods. We learned about character vs. block I/O and which I/O polling method is appropriate for each device. We also learned about serial vs. parallel transmission.

### Reading Journal Week 9
This week, we learned about networking topologies and addressing. We also learned about the OSI and TCP/IP models and how they relate to our understanding of networks. We learned about MAC, IPv4, and IPv6 addresses and how they are structured and used. We also did some troubleshooting using the **ping** and **tracert** commands.

## NET-150 Labs
### Lab 1-1
In this lab I used **ipconfig** and **ipconfig /all** to determine my IP address, subnet mask, default gateway, MAC address, and DNS servers. I also used **ping** to check connectivity, along with **tracert** and **nslookup** utilities. 

**ipconfig** command is used to display the IP information from your ethernet adapters. You use it by typing **ipconfig** into the command line. You can use the **ipconfig /all** command to display more information. <br />
**ping** is used to verify connectivity to another device. You use it by typing **ping (IP or URL)** at the command prompt. <br />
**tracert** verifies connectivity to another device by displaying the router hops that the packet takes on its trip. You can use it by typing **tracert (IP or URL)** into the command prompt. <br />
**nslookup** is used to display information about a specific domain name. To use it, type **nslookup (domain URL)** into the command prompt. <br />

You can open the command prompt in Windows 10 by typing **cmd** into the search box.

### Lab 2-1
In this lab I set up a basic network with switches and PCs. I configured the IP information on two of the end devices and got a successful ping. I used the Device-Type selection box to deploy devices. By selecting the lightning icon, I can find an assortment of cables to connect the devices. I used copper straight through cables to connect the PCs to the switches by selecting the cable, selecting the desired port on the first device, and selecting the desired port on the second device. On a Packet Tracer PC, you can find the command line interface by clicking on the PC, going to the "Desktop" tab, and selecting "Command Prompt."

### Lab 2-2
In this lab I used Wireshark to view ICMP packets and collect MAC address information. I selected the Wifi interface because I was using wifi. I applied a ICMP filter to Wireshark so that it was easy to view the packets I needed. The MAC addresses are found under the Ethernet II frame, however it is important to view both the request and reply packets to find the correct MAC address. I used the **ipconfig /all** command and **ping**. 

### Lab 3-1
In this lab I used Wireshark to analyze what an ARP packet contains. I opened an admin command prompt by using the search bar to search for "cmd" and then performing a right-click and selecting "Run as Administrator." I cleared the arp cache using the command **netsh interface ip delete arpcache**. In Wireshark, I filtered the output to solely ARP packets by typing "arp" into the filter. It was important to make sure to click the red button to stop the capture after the ping goes through.

### Lab 3-2
In this lab I used Packet Tracer to set up a simple network with a switch and 4 PCs. I assigned IP and MAC addresses by clicking the desired PC and using the IP configuration tab. I entered admin mode on the switch by typing **en** short for **enable**. I found the mac address table by typing **show mac-address-table** in admin mode.

### Lab 4-1
In this lab I observed how a layer 3 switch routed an ICMP packet between networks. I set the gateway address in the IP Configuration tab in Packet Tracer. You need to set up the ip address of the interfaces by selecting them in the Config tab or using the global configuration command in the CLI, **ip address [ip addr] [mask]**. On the right side of Packet Tracer, you can switch between realtime and simulation modes, which change how you view the packets traveling the network. You are able to capture network traffic in simulation mode, and apply protocol filters using the "Edit Filters" option.

### Lab 5-1
In this lab I practiced converting decimal IPs into binary. To convert an octet of an IP address, I subtract 2^7-n, where n is 0 and increments by 1 after every subtraction attempt, from the total number and record a 0 if the subtraction was impossible and a 1 if the subtraction was possible. This leaves me with an 8 bit binary number with a remainder of 0 on the original number (assuming it was 255 or less). To find the Network ID/ Host ID of a network you must convert the subnet mask and IP you are analyzing to binary. If you line up the two binary numbers one on top of the other, the bits on the IP that correspond to a 1 from the subnet mask are the network ID, and the bits that correspond to the 0s are part of the host ID. To create a subnet within an IP address, you need to borrow a host bit from the subnet mask and flip it from 0 to 1. 

### Lab 5-2
In this lab, I practiced subnetting a /24 network into multiple /27 networks. To subnet the network, I use a notepad doc or physical paper to write down the starting network and mask in both dotted decimal and binary. Then, I determine how many networks I need and how many bits I need to take. In this case I needed to make 6 networks. Taking 1 bit from the host portion would give us 2 subnets, 2 bits would give us 4 subnets, and 3 bits would give us 8 subnets (2^(borrowed host bits) = total subnets). 2^(host bits) gives us the distance between network addresses of each subnet, and if we subtract 2 then we get the total amount of usable IP addresses on one subnet. You can determine the broadcast address of a subnet by looking at its network address, finding the highest usable IP address, and the broadcast address will be the very next address. 

### Lab 6-1
In this lab, I used a /24 network to create 4 /26 networks. If you want to create X amount of subnets, you need to take "n" number of host bits so that 2^n >= X. 

### Lab 6-2
In this lab, I used the addressing from lab 6-1 to actually configure end devices and a router in packet tracer. I found it easiest to set up the router through the command line.

### Lab 7-1
In this lab, I used the windows traceroute command to analyze the route and hops a packet took.

### Lab 9-1
In this lab, I set up basic static routing on a router with reference static routes that were given. To enter config mode, you must type "conf t" or "configure terminal" from privileged exec mode. To configure a static route, you use the command **ip route** (Destination Network Address) (Associated Subnet Mask) (Next hop address).

### Lab 9-2
In this lab, I made and configured a network using a single address pool. This pool was 154.103.16.0/21, which has a range from 154.103.16.0-154.103.23.255. I was able to divide this into four /23 networks, each capable of supporting 510 hosts. When a router receives a packet, it looks at the IP information it contains, specifically the destination network. It then references its routing table to determine where to forward the packet. If there is a corresponding entry in the table, the packet is successfully forwarded. If there is no entry, it will drop the packet and an error is returned to the source. 

### Lab 10-1
In this lab, I configured RIPv2 dynamic routing across a 3 router network on Packet Tracer. I had to enable RIPv2 by entering the correct configuration mode with the **router rip** command entered in global config mode. Then use the command **version 2** to enable RIPv2. A RIP enabled router should advertise its directly connected networks. To advertise a network, you use the command **network [network addr]**. To view the PDU details in Simulation Mode, you can click on the packet you want in the list on the right side of the screen, or on the envelope traversing the network.

### Lab 10-2
In this lab, I configured a network using the address pool of 182.150.12.0/21. I subnetted this pool into a few different sized networks, and configured them across two routers so that they were able to communicate using the RIPv2 routing protocol. You can find the routing table of a router by issuing the **show ip route** command at privileged exec or "enable" mode. 

### Lab 11-1
In this lab, I configured three VLANs across three switches so that devices of the same VLAN could communicate across the switches. You can create a VLAN in the config tab of PT by entering the desired name, VLAN number, and clicking the "Add" button. You can also use the CLI to create a vlan by typing **vlan [number]** in global config mode. You can set a switch to access or trunk mode by going to the interface configuration mode of the desired interface, and then using the command **switchport mode (access/trunk)**. 

### Lab 11-2
In this lab, I connected a router that had pre-configured subinterfaces to act as default gateways for the VLANs I set up in lab 11-1. For devices on different VLANs to ping one another, there must be a router or routing protocol in place to route packets between VLANs, along with proper trunk links.

### Lab 12-1
In this lab, I used a GUI interface on a wireless router to configure an access point for 3 laptops to connect to. I then configured two ports on a router and a web server IP so that the laptops could reach the web server. 

## SYS-255 Labs
### Lab 01
In this lab I learned quite a lot of new things. I started by assigning interfaces of a firewall in a CLI and matched the associated MAC addresses with that of the interfaces in the vCenter settings page to ensure I had connected everything correctly. I do not fully understand why we named the WAN interface em0 and em1, however I assume it is good practice. The book _Practical OPNsense: Building Enterprise Firewalls with Open Source_ ([books.google.com](https://books.google.com/books?id=yhowEAAAQBAJ&pg=PA53&lpg=PA53&dq=why+interface+is+named+em0+and+em1&source=bl&ots=KoeOvBhg8N&sig=ACfU3U3LKTWx19CilnVo4_t-EgHb7pUVOQ&hl=en&sa=X&ved=2ahUKEwjmu6GewNvyAhXqmeAKHbSgDBcQ6AF6BAgmEAM#v=onepage&q=why%20interface%20is%20named%20em0%20and%20em1&f=false))states that em refers to Intel network adapters. 
<br /> I then configured the interfaces with IP addresses. Next, I moved over to the workstation where I ensured the correct network was selected and I proceeded to create a local admin account through the **lusrmgr.msc** tool. This tool was also new to me, however I have used the Computer Management tool before, which has similar capability. I was able to find an article where I learned this tool does not come with Windows 10 Home by default ([gearupwindows.com](https://gearupwindows.com/how-to-enable-local-user-and-group-management-lusrmgr-msc-console-in-windows-10-home-edition/#:~:text=2021%20by%20kamlesh-,Local%20User%20and%20Group%20Management%20(lusrmgr.,Windows%208.1%2C%20and%20Windows%2010.))).
<br />Once I set the correct IPv4 address, I moved on to setting up the firewall in a GUI. It was similar to accessing a router GUI in that you type the IP of the firewall into the URL of a web browser. The newest part of this lab to me was setting the hostname and domain name in the firewall settings. I am not completely sure what changes this would make to a network in the grand scheme of things, however I do recognize these are important configuration steps.
<br /> A command that I used that will definitely come in handy in the future is **tracert -h (#) (destination)**. The **-h** handle allows you to specify the maximum amount of hops that the command will run through. 
