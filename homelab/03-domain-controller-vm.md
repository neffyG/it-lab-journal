# Lab 03: Domain Controller VM
<!-- summary: Deployed Windows Server 2025 on an isolated pfSense network with a static IP, UEFI Secure Boot, and a minimal hardware profile. -->

## Goal
Build a Windows Server 2025 VM called **DC01** on the isolated lab network, ready to become the domain controller for Active Directory.

## Setup

| Setting | Value | Why |
|---|---|---|
| OS | Windows Server 2025 Standard Evaluation (Desktop Experience) | Free for 180 days |
| CPU / RAM / Disk | 4 cores / 8 GB / 80 GB | Enough for AD, DNS, and later DHCP |
| Firmware | UEFI with Secure Boot | Blocks unsigned bootloaders, like real servers |
| Network | Custom VMnet (pfSense LAN) | Keeps it isolated behind the firewall |
| Removed | Sound card, USB controller | A server doesn't need them; less to attack |

## How it works
1. Created the VM with "install the OS later" to skip VMware's Easy Install.
2. Installed Windows Server from the evaluation ISO.
3. Gave it a static IP. A domain controller is also the network's DNS server, so its address can never change.

```powershell
Get-NetAdapter
New-NetIPAddress -InterfaceAlias "Ethernet0" -IPAddress 10.10.10.5 -PrefixLength 24 -DefaultGateway 10.10.10.1
Set-DnsClientServerAddress -InterfaceAlias "Ethernet0" -ServerAddresses 10.10.10.1
```

4. Tested the connection through pfSense:

```powershell
Resolve-DnsName microsoft.com
Test-NetConnection microsoft.com -Port 443
```

```
RemoteAddress    : 150.171.109.149
RemotePort       : 443
SourceAddress    : 10.10.10.5
TcpTestSucceeded : True
```

5. Renamed the server:

```powershell
Rename-Computer -NewName DC01 -Restart
```

![DC01 Server Manager](screenshots/04-dc01-server-manager.png)

## Problems and fixes
- **`ping 8.8.8.8` timed out, but DNS worked.** At first the new IP was still "Tentative" (Windows checks that no other device uses the address first). After that, ping still failed while `Test-NetConnection` on port 443 succeeded. So web traffic works and something is blocking ICMP (ping), probably a pfSense firewall rule. Next step: check the pfSense rules.
- **Ctrl+Alt+Del didn't reach the VM over remote desktop.** My PC caught it. Fixed with VMware's **VM → Send Ctrl+Alt+Del**.
- **VMware's wizard has no option for a custom network.** I picked NAT, then changed it to the custom VMnet in the VM settings before the first boot.

## Result
DC01 runs Windows Server 2025 at 10.10.10.5 on the isolated lab network, reaches the internet through pfSense, and is ready to be promoted to a domain controller.
