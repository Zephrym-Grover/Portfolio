# Virtualized Environment For HAProxy Web Servers


## Project Overview

### Network Diagram (used Claude to help with image generation)
<img width="637" height="492" alt="image" src="https://github.com/user-attachments/assets/4e31102d-e9bf-498f-a9dc-49ba249fc154" />

### Purpose: 
To Create a load-balanced web server environment with automatic failover.

### Scope:
This project will load-balance two Apache servers using PfSense HAProxy to cycle requests in round-robin fashion. When a client accesses the website, the website should display information at the bottom based on which server is being used to serve the client the information.
It should also have a way of ensuring that changes made to one are made to the other, so that they are functionally the same website.  It will also have automatic failover, ensuring that if one server fails, the other takes over.

### Implementation Timeline:
<img width="340" height="1001" alt="image" src="https://github.com/user-attachments/assets/a97b99b7-7782-40a7-909d-b7b04aeb2196" />

## Step I - Create Virtual Machines

- [x] Create Windows Server 2025 VM
- [x] Create two Ubuntu Server VMs
Ruffnut:
<img width="687" height="482" alt="image" src="https://github.com/user-attachments/assets/3f15a0b9-8b03-4f8f-856a-4dd4e8b870d2" />

Image: Creating an account for an Ubuntu install
Tuffnut:
<img width="686" height="485" alt="image" src="https://github.com/user-attachments/assets/7c430874-a528-46c7-8c63-56b3d47afc70" />

Image: Creating an account for second Ubuntu install

- [x] Create pfSense VM
- [x] Create Windows 11 Client Computer VM
### All virtual machines were created using Proxmox VE

## Step II - Configure Windows Server

- [x] Promote to Domain Controller
<img width="925" height="453" alt="image" src="https://github.com/user-attachments/assets/0e9d2e03-8dfa-4b1c-b22d-568032a1bf99" />

Image: Promoting Server "Stoic" to Domain controller via PowerShell

- [x] Install ADDS services
- [x] Install DHCP
- [x] Install DNS
- [x] Configure "Spark NIC" to access outside internet
<img width="497" height="142" alt="image" src="https://github.com/user-attachments/assets/b8bfb0b9-4f5f-4620-9074-9dab387398f4" />

Image: Network settings for "Spark" NIC

- [x] Configure "Gas NIC" to 192.168 private address space
<img width="440" height="117" alt="image" src="https://github.com/user-attachments/assets/89f762da-272c-4d6a-8c8f-8032f24c15d5" />

Image: Network settings for "Gas" NIC

- [x] Install RRAS
<img width="771" height="91" alt="image" src="https://github.com/user-attachments/assets/9d9e5a02-55a6-42fe-a5a8-06f36b9efade" />


- [x] Configure DHCP scope (make sure to exclude 1.1-1.99)
<img width="710" height="60" alt="image" src="https://github.com/user-attachments/assets/d031fa1e-c7f4-4b89-8f3a-3251df916bdd" />

Image: DHCP scope on test version of Tuffnut

<img width="495" height="178" alt="image" src="https://github.com/user-attachments/assets/e03b4ecf-105c-42d0-881c-6b4daaa8aa2b" />

- [x] join Hiccup to domain via DHCP lease


- [x] Verify connectivity with vmPing

<img width="657" height="330" alt="image" src="https://github.com/user-attachments/assets/d093c20b-7101-4af7-a001-7145f13f4b09" />






