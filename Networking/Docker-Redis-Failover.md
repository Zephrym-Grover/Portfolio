# Docker Deployment & Redis Failover | CITA 320 Final Exam - Hands-on

CITA 320 Final Exam | 
Zephrym Grover | 
SUNY Morrisville | 
CITA 320: Network Administration | 
Professor Chen | 
12/8/2026 | 

### Overview:

For my CITA 320 Final Exam, I was tasked with deploying a set of Docker machines. One was 

### Tools Used:

1.) Proxmox Virtual Environment

2.) Ubuntu Linux Server x2

3.) ClickPaste (This saved SOOOO much time on the exam, mainly because it allowed me to cowork with Claude and paste Claude's output directly into my terminal.

### Step 1: Network Environment Setup

#### Roster of Virtual Machines
<img width="1072" height="237" alt="image" src="https://github.com/user-attachments/assets/9c5c1903-99f5-48cd-b529-388537c43368" />

Instructor stated that we should create two blank Linux servers prior to the final exam. Mine were both cloned from my "Tuffnut" Apache VM (See Virtualization Project). This meant that it was mostly blank, but did require the following commands to return to a blank canvas:

sudo systemctl stop apache2

sudo nano /etc/50-cloud-ini/ens18.yaml

In the ens18.yaml file, remove the existing static IP address and allow for IPv4 DHCP addresses. This allows it to connect to the outside internet for the package downloads.

### Step 2: Download necessary packages

sudo get-update
sudo upgrade -y
sudo install docker



