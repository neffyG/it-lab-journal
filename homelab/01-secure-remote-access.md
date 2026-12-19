# Lab 01: Secure Remote Access
<!-- summary: Remote access to the lab host over Tailscale and RustDesk, secured with an IP allowlist and two-factor authentication, with no ports exposed to the internet. -->

## Goal
Control my lab PC from my MacBook, from anywhere, without opening any ports to the internet.

## Setup
- **PC:** Windows Home, runs the lab
- **Laptop:** MacBook
- **Tailscale:** private encrypted network between my own devices
- **RustDesk:** free, open-source remote desktop

Windows Home can't accept Remote Desktop (RDP) connections, so I used RustDesk instead.

## How it works
1. Installed RustDesk on both machines (installed as a service on the PC so it starts with Windows).
2. Connected from the Mac using the PC's **Tailscale IP**, not RustDesk's public ID. The traffic stays inside my private Tailscale network.
3. Locked it down in RustDesk's security settings:

| Setting | Why |
|---|---|
| Direct IP access on | Connect straight over Tailscale |
| IP whitelist: only my Mac | Any other address is rejected, even with the password |
| Permanent password only | No rotating one-time passwords |
| Two-factor authentication | Every connection needs a code from my phone |
| Auto-close idle sessions | Forgotten sessions end on their own |
| LAN discovery off | Other devices on my Wi-Fi can't see the PC |
| RDP session sharing off | Not needed, so turned off |

4. Set the PC to never sleep so it's always reachable.

![RustDesk security settings](screenshots/01-rustdesk-security-settings.png)

## Problems and fixes
- **Windows Home has no RDP server.** The built-in Remote Desktop only works on Pro, Enterprise, or Education. Fixed by using RustDesk over Tailscale.
- **The IP whitelist shows a warning icon.** That's normal. It's a reminder that only listed IPs can connect.

## Result
I can manage the lab from my laptop anywhere. Nothing is exposed to the internet: no port forwarding, an IP whitelist, and two-factor authentication.
