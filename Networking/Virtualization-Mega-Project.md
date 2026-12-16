# Virtualization Mega - Project for CITA 320

## THE PLAN

### Scenario: AD/DHCP/DNS/File domain + pfSense HAProxy load-balanced Apache web tier

Or... Active Directory, DHCP, and DNS are handled by a Windows server. PFSense handles firewalling, routing, and load balancing for two Apache Web Servers hosting a website (no clue what I want to host yet)



Project Overview

Purpose: 
To Create a load-balanced web server environment with automatic failover.

Scope:
This project will load-balance two Apache servers using PfSense HAProxy to cycle requests in round-robin fashion. When a client accesses the website, the website should display information at the bottom based on which server is being used to serve the client the information.
It should also have a way of ensuring that changes made to one are made to the other, so that they are functionally the same website.  It will also have automatic failover, ensuring that if one server fails, the other takes over.

Deliverables
1. Network diagram showing devices, IP addresses, services, and data flow

1. Network panel showing dual-NIC setup

Image: Virtual hardware panel of Windows Server 2025 "Stoic". Dual-NIC configuration is highlighted.
1. ipconfig /all showing logical dual NIC setup

Image: PowerShell command from Stoic showing two NICs before configuration
1. vmPing screenshot from server demonstrating network connectivity

Image: VMPing showing connectivity between Stoic, Astrid, Ruffnut and Tuffnut (using DHCP IPs), Hiccup, and external internet
1. Screenshot of Domain Controller set up to run DHCP, DNS, ADDS, and RRAS

Image: Stoic DC with ADDS, RRAS, DHCP, and DNS
1. ruffnut & tuffnut successfully resolving google.com
RUFFNUT

Image: Ruffnut displaying it's DNS server is 192.168.1.1 (stoic's IP)

Image: Ruffnut resolving Google.com using 192.168.1.1 as its DNS server

Image: Ruffnut joined to domain and resolving the name of the Stoic via Stoic's DNS server
TUFFNUT

Image: Tuffnut displaying it's DNS server is 192.168.1.1 (stoic's IP)

Image: Ruffnut resolving Google.com using 192.168.1.1 as its DNS server

Image: Ruffnut joined to domain and resolving the name of the Stoic via Stoic's DNS server


1. Screenshot of DHCP scope configuration (exclude 1.1-1.99)

Image: Stoic's DHCP scope for Hiccup and other client computers

1. Screenshot of Hiccup in Active Directory Users & Computers

Image: Hiccup joined to the grover596.local domain (Hiccup side)

Image: Hiccup in Active Directory Users & Computers

Image: Hiccup showing up in a Get-ADcomputer command

1. Screenshot of PfSense Firewall rules w/ deny all rule at the bottom

Image: pfSense w/ deny all rule at bottom

1. Screenshot of HAProxy setup on PfSense

Screenshot of Apache pool (Tuffnut was broken in this screenshot but fixed later)

1. Screenshot of PHP hostname on Apache side


