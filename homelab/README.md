# Home Lab

A small company network running as virtual machines on my PC. I use it to practice Windows Server, Active Directory, networking, and security monitoring.

## Network

```mermaid
flowchart TB
    internet[Internet] --> router[Home router]
    router -->|WAN| pfsense[pfSense<br/>router + firewall]
    subgraph lab[Lab network 10.10.10.0/24 - isolated]
        ubuntu[UBUNTU-01<br/>10.10.10.10]
        dc01[DC01<br/>10.10.10.5<br/>lab.internal]
        win11[Windows 11 client<br/>planned]
    end
    pfsense -->|LAN 10.10.10.1| lab
```

All lab machines sit on their own virtual network behind pfSense. They can reach the internet, but my home devices can't see them, and nothing I break in the lab reaches my home network.

## Machines

| VM | OS | IP | Job |
|---|---|---|---|
| pfSense | pfSense | 10.10.10.1 (LAN) | Router, firewall, NAT |
| DC01 | Windows Server 2025 | 10.10.10.5 | Domain controller + DNS for lab.internal |
| UBUNTU-01 | Ubuntu Server 26.04 | 10.10.10.10 | Linux server, later Splunk |
| Windows 11 client | Windows 11 Enterprise | DHCP | Domain-joined workstation (planned) |

**Host:** Intel i9, 64 GB RAM, VMware Workstation Pro. All software is free (evaluation editions and open source).

## Labs

| # | Lab | What I did |
|---|---|---|
| 01 | [Secure remote access](01-secure-remote-access.md) | Control the lab PC from my laptop with no open ports |
| 02 | [Organizing VM storage](02-organizing-vm-storage.md) | Moved VMs into one folder each with PowerShell |
| 03 | [Domain controller VM](03-domain-controller-vm.md) | Built DC01 with a static IP behind pfSense |
| 04 | [Promoting the domain controller](04-promote-domain-controller.md) | Made DC01 the domain controller and DNS server for lab.internal |
