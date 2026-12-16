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







