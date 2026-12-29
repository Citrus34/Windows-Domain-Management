Windows-Domain-Management

Basic application of Windows Server and Active Directory using Virtual Box VMs and free Windows ISOs, followed by some examples of Powershell Scripting, and some basic troubleshooting of issues that arise in an environment like this. The Lab is separated into 4 parts

1. Initial Setup
2. Domain Creation
3. OUs, Groups, Users, and Policies
4. Scripting and Basic Troubleshooting

### 1. Initial Setup

    My main desktop uses Windows 11 Home, so I went with Oracle VirtualBox, and created a private NAT Network for the devices in this lab. In Powershell:

    $vbm = 'C:\Program Files\Oracle\VirtualBox\VBoxManage.exe'
    & $vbm natnetwork add --netname LabNat --network "10.10.10.0/24" --enable --dhcp on
    & $vbm list natnetworks
    Name:         LabNat
    Network:      10.10.10.0/24
    Gateway:      10.10.10.1
    DHCP Server:  Yes
    IPv6:         No
    IPv6 Prefix:  fd17:625c:f037:2::/64
    IPv6 Default: No

I then created 2 Virtual Machines in VirtualBox, DC01 and CLIENT01, with the following configurations:

<img width="448" height="265" alt="Device configs" src="https://github.com/user-attachments/assets/332b5db5-a39a-4112-a7b4-367362f19f88" />


I got ISO files for both Windows Server 2025 and Windows 11 from Microsofts official websites, and after some basic setup of Admin credentials on DC01, creating a domain user on CLIENT01, and running some Windows updates, rthe devices were ready to begin.

<img width="901" height="619" alt="DC01 running" src="https://github.com/user-attachments/assets/6d9e9ffd-b868-4ec6-98f8-ea730067b301" />
<img width="817" height="626" alt="CLIENT01 running" src="https://github.com/user-attachments/assets/4f25c616-5842-4f3f-89c7-fd1ab440c66c" />

### 2. Domain Creation

### 3. OUs. Groups, Users. and Policies

#### 4. Scripting and Basic Troubleshooting
