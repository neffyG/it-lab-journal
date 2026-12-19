# Lab 04: Promoting DC01 to a Domain Controller
<!-- summary: Promoted DC01 to domain controller for a new Active Directory forest (lab.internal), set up integrated DNS with forwarding, and resolved time sync and DNS registration issues. -->

## Goal
Turn DC01 into the domain controller for a new Active Directory domain, **lab.internal**, and make it the DNS server for the lab.

## Setup
- DC01: Windows Server 2025, static IP 10.10.10.5, gateway and DNS 10.10.10.1 (pfSense)
- Snapshot taken first: **Clean install - before AD**

| Setting | Value | Why |
|---|---|---|
| Domain name | `lab.internal` | `.internal` is reserved for private networks, so it can never clash with a real website |
| Short (NetBIOS) name | `LAB` | Used when signing in as `LAB\Administrator` |
| Functional level | Windows Server 2025 | Only 2025 servers will join this lab |
| DNS server | Installed with AD | Computers find the domain controller through DNS |

## How it works
1. **Checked the basics before promoting.** Name is DC01, IP is static, Windows Update is clean, time zone is right. These are painful to change after a server becomes a domain controller.
2. **Installed the AD DS role** from Server Manager. This only copies the software.
3. **Promoted the server** with "Add a new forest". Before installing, I saved the PowerShell the wizard generates ([promote-dc01.ps1](scripts/promote-dc01.ps1)). Every wizard choice is one line of `Install-ADDSForest`. The DSRM (recovery) password is left out of the script on purpose, so the script is safe to share.

![Promotion script](screenshots/05-promotion-script.png)

4. **Rebooted and signed in as `LAB\Administrator`.** Server Manager now shows the domain, and the firewall switched to the Domain profile.

![DC01 on lab.internal](screenshots/06-dc01-joined-lab-internal.png)

5. **Checked that it worked:**

```powershell
Get-ADDomain | Select-Object DNSRoot, NetBIOSName, DomainMode
Get-DnsClientServerAddress -AddressFamily IPv4
nslookup -type=SRV _ldap._tcp.dc._msdcs.lab.internal
nslookup google.com
dcdiag /q
net share
```

- The domain is `lab.internal` / `LAB` at the 2025 level.
- DC01's DNS changed from 10.10.10.1 to **127.0.0.1**, so it now asks itself. pfSense has never heard of lab.internal, so only DC01 can answer for it.
- The SRV lookup ("who is the domain controller?") returns **dc01.lab.internal, 10.10.10.5, port 389 (LDAP)**. This is how computers will find the DC when they join the domain.
- The promotion moved pfSense into DNS **Forwarders**, so anything DC01 doesn't know (like google.com) gets passed to pfSense.
- `net share` shows **SYSVOL** and **NETLOGON**, where Group Policy and logon scripts live.

```
any lab PC  →  DC01
                ├─ lab.internal?  → DC01 answers
                └─ anything else? → pfSense → internet
```

![DNS forwarder set to pfSense](screenshots/08-dns-forwarder-pfsense.png)

## Problems and fixes
- **Windows Update couldn't connect.** The pfSense VM was powered off, so DC01 had no way out. I found it by testing one step at a time: ping pfSense, then DNS, then port 443. Now I start pfSense first, every time.
- **DC01's clock was an hour off.** The time zone was wrong. Domain logins use Kerberos, which rejects logins when clocks are more than 5 minutes apart, and the DC is the time source for the whole domain. Set it to Arizona (US Mountain Standard Time, no daylight saving) before promoting.
- **I checked the wrong role at first.** I picked AD Certificate Services instead of AD Domain Services. Caught it before installing. Only the certificate management tools stayed, which do nothing on their own.
- **`lab.internal` had no IP address in DNS.** It only returned an SOA record (who owns the zone) and no A record (name → IP). The Netlogon service hadn't registered the DC's records yet after the first boot. Fixed with:

```powershell
ipconfig /registerdns
Restart-Service netlogon
```

![A record fixed](screenshots/07-dns-a-record-fixed.png)

- **The first `nslookup google.com` timed out.** The DNS cache was empty, and the full trip through pfSense took longer than nslookup's 2-second limit. The second try and `Resolve-DnsName` worked right away.
- **`dcdiag` reported errors.** They were about an unexpected shutdown on Dec 13, logged when the VM booted today, before the promotion. Old events, not a current problem. Lesson: check *when* an error happened. Also: shut VMs down from inside Windows before turning off the PC.

![dcdiag showing old shutdown events](screenshots/09-dcdiag-old-shutdown.png)

## Result
DC01 is the domain controller and DNS server for **lab.internal**. It answers for the domain, forwards everything else to pfSense, and passes its health checks. Snapshot taken: **AD installed - clean**. Next: create users and groups, then join a Windows 11 client to the domain.
