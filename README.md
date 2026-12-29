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

<img src="file:///C:/Users/cmbea/Pictures/Typedown/0a1dcf72-0d3f-47d5-ac10-cce8ab055944.png" title="" alt="0a1dcf72-0d3f-47d5-ac10-cce8ab055944" style="zoom:50%;">

I got ISO files for both Windows Server 2025 and Windows 11 from Microsofts official websites, and after some basic setup of Admin credentials on DC01, creating a domain user on CLIENT01, and running some Windows updates, rthe devices were ready to begin.

<img title="" src="file:///C:/Users/cmbea/Pictures/Typedown/c591b28b-046e-4064-9354-0075f29ead57.png" alt="c591b28b-046e-4064-9354-0075f29ead57" style="zoom:25%;">
<img title="" src="file:///C:/Users/cmbea/Pictures/Typedown/f4f4f725-fd92-488b-aefd-6a56558f4439.png" alt="f4f4f725-fd92-488b-aefd-6a56558f4439" style="zoom:25%;">

### 2. Domain Creation

### 3. OUs. Groups, Users. and Policies

#### 4. Scripting and Basic Troubleshooting
