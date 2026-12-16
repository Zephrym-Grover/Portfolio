# IPv6 Router Attacks

### NOTE: All techniques used were performed within an isolated virtual lab environment with the explicit permission of the owner of that virtual lab environment. Do NOT use these techniques against a real network. This may be considered a crime which you CAN be prosecuted for!!!

#### Overview 
IPv6 Router Advertisements (RA's) are used by hosts to automatically configure IPv6 network settings through Stateless Address Autoconfiguration (SLAAC). 
While convenient, Router Advertisements can easily be exploited by attackers. This is for a few reasons:

1.) Any computer can create a Router Advertisement
2.) False Router Advertisements can look like a proper Router Advertisement

These can be used for:

1.) On-Path Attacks
2.) Denial-of-Service
3.) Unauthorized network surveillance

In this lab, I created a false IPv6 Router Advertisement with my Kali machine, sent it out on the network, picked it up with WireShark, and analyzed both the packet and the effects that such an attack could have.

### Network Setup

### NOTE: This ENTIRE network was done behind a pfSense firewall with a deny-all rule to outgoing ICMP traffic from my Kali Machine. In addition to the Student Datacenter and the Campus firewall, this ensures that there is not a rogue Kali machine with red-teaming tools with the ability to access the internet. This is VERY important.

### Network Diagram

### Roster of Virtual Machines

## Step 1: Baseline Assessment
Part 1: Baseline IPv6 Assessment On Windows: 
ipconfig /all 

  <img width="560" height="256" alt="image" src="https://github.com/user-attachments/assets/aee0f27d-bd8a-43fd-9bf2-ec9453f6c892" />

Where I am located in the United States, most networks use IPv4 by default. In other parts of the world, IPv6 is the more prominent addressing system. Most devices in the US are built to handle both IPv4 and IPv6. This is how I have an IPv4 address and default gateway, but a link-local address as well.
IPv4 Address: 192.168.1.151
Default Gateway: 192.168.1.1
Link local Ipv6 address: fe80::9c98:9cca:3e92:d8c5%12 

This link-local address was configured using SLAAC. This means that the computer does not need a DHCP server to configure it's address; it configures it automatically.

Even in an environment where IPv4 is the scheme being used to handle IP addressing, IPv6 functionality is still sitting there on most devices. If left unconfigured, IPv6 functionality is an exposed attack surface.

#### Baseline Traffic

To gather baseline traffic, this requires a little bit of equipment. Namely, WireShark. I ran WireShark from a Windows 11 Client VM attached to my network. WireShark is easy to use and configure. Most of my network uses IPv4 traffic, but as you can see, there is some IPv6 traffic going through my network at all times

<img width="926" height="239" alt="image" src="https://github.com/user-attachments/assets/c7fc9e64-ff93-45cb-a242-6b1f3e769182" />

The visible traffic includes:
Neighbor Solicitations
Router Solicitations
Multicast Report Listener Messages

The custom image of pfSense that I was using for this lab had IPv6 functionality turned off, and it was not cooperating with the rest of the network. Otherwise, Router Advertisements would be seen regularly as well. Interestingly, this issue led me to creating the false Router Advertisement packet using Kali Linux, demonstrating the whole point of this lab

Router Advertisements include:

Source Address
Destination Address
IPv6 Source
IPv6 Destination

I used these, as well as Claude Code to help me craft a Router Advertisement packet using Kali Linux and a Python script, as demonstrated below:

<img width="915" height="266" alt="image" src="https://github.com/user-attachments/assets/c24329db-607a-4477-a4b3-dac095663e6e" />

And here is the Router Advertisement packet showing up on my WireShark:

<img width="923" height="213" alt="image" src="https://github.com/user-attachments/assets/63ed4634-b63f-4090-b340-455998d37931" />

<img width="735" height="440" alt="image" src="https://github.com/user-attachments/assets/8e0ffbd1-48cd-454c-84c8-99b330e2818e" />

At this point, the actual attack is complete. In an environment like the one I have set up, where both the Windows computer running WireShark and the Kali Linux have the same default gateway, it would be very easy to trick a device into sending all of its traffic through the Kali machine rather than directly to its default gateway / domain controller. This would allow a Kali user with WireShark installed to intercept every single packet going through that machine. Whether this is used to capture or leak sensitive information, or create a black hole, or chain multiple devices to the Kali machine to create a Denial-of-Service, that is all up to the attacker now.

### Attacks that can be done once a computer connects to a false router:

Adversary-in-the-Middle – “On Path Attack” 
An “On Path Attack” could easily be set up with a rogue router advertisement. The device connects to the rogue router, and any traffic on that device is subject to interception through something like a Wireshark packet capture by the rogue router. 
 
Active Scanning 
Before or during an attack, an attacker can send Router Advertisements and observe responses to map which devices answer as routers, discover prefixes in use, and identify the network's IPv6 addressing scheme, similar to what I saw on my Wireshark while waiting to get the RA packet sent. Most companies run “dual stack”, with ipv4 configured and ipv6 there but not used, opening it up as an unmonitored attack surface. 
 
Network Sniffing 
Once an attacker is in on a network like this, they can achieve a wealth of information. This is partially because devices trust network neighbors by default in many cases. This includes credentials, allowing for an attacker to escalate their privileges and further their attack position. 


## Preventative Measures:

1.) Have a regularly updated roster of every router used by the organization. It should include operating system and MAC address. Any device sending Router Advertisements that is not on this roster should be immediately taken offline pending investigation

2.) Any devices commencing unusual activity should be quarantined pending investigation. For instance, if a computer from Human Resources begins running WireShark and a Python shell, it should be taken down immediately.

3.) Any devices running unusual operating systems should be quarantined. Most organizations use primarily Windows machines, with a few Linux machines in the server room. Under this configuration, those Linux machines should be specifically whitelisted by MAC address, and any other Linux devices (especially a Kali Linux, which if it's anything like mine, it can carry software almost no business wants inside its network), should be either blacklisted or all of their traffic must go through a DMZ

4.) ICMPv6 should be disabled unless there is a reason why the organization needs to be using IPv6. If so, it should be properly secured, the firewalls MUST be configured to parse IPv6 traffic, and internal controls and monitors should be placed especially on IPv6 traffic.

### Controls

There are some specific controls designed to protect against these types of attacks. For example:

<img width="852" height="387" alt="image" src="https://github.com/user-attachments/assets/43f24cb0-effb-446e-a809-eabe8e6433df" />









