# Lab 02: Organizing VM Storage
<!-- summary: Reorganized VMware virtual machines into a per-VM folder structure with PowerShell, checking for file locks before moving any data. -->

## Goal
Give every VM its own folder so the lab stays easy to manage as it grows.

## Setup
- VMware Workstation Pro on Windows
- All VMs live in `C:\VMs`
- PowerShell

The Ubuntu VM's files were loose in `C:\VMs`, mixed with the pfSense folder and lock files.

## How it works
1. Shut down the VM fully (not suspended) and removed it from VMware's library. The files stay on disk.
2. Checked that VMware wasn't still holding the files open:

```powershell
Get-Process vmware* -ErrorAction SilentlyContinue
```

Only background services showed up (`vmware-authd`, `vmware-tray`, `vmware-usbarbitrator64`). The ones that lock VM files are `vmware` (the app) and `vmware-vmx` (a running VM), and neither was running.

3. Created a folder for the VM, deleted the old lock folders, and moved everything else in:

```powershell
New-Item -ItemType Directory C:\VMs\UBUNTU-01
Get-ChildItem C:\VMs -Directory -Filter *.lck | Remove-Item -Recurse -Force
Get-ChildItem C:\VMs | Where-Object { $_.Name -notin "ISO's","pfSense","UBUNTU-01" } | Move-Item -Destination C:\VMs\UBUNTU-01
Rename-Item "C:\VMs\ISO's" ISOs
```

4. Reopened the VM in VMware from `C:\VMs\UBUNTU-01\UBUNTU-01.vmx` and chose **I Moved It**.

Final layout:

```
C:\VMs
├── DC01
├── ISOs
├── pfSense
└── UBUNTU-01
```

## Problems and fixes
- **Lock files (`.lck`) were still there.** They were updated recently, which meant VMware still had the VM open. I closed VMware fully before moving anything. Moving files from a running VM can corrupt it.
- **The `ISO's` folder had an apostrophe.** Apostrophes break scripts, so I renamed it to `ISOs`.
- **`apt update` couldn't reach the internet.** UBUNTU-01 sits behind the pfSense VM, which was powered off. No router meant no internet. The VM itself was fine.

![Ubuntu booted after the move](screenshots/02-ubuntu-booted-after-move.png)

![apt update failing because pfSense was off](screenshots/03-ubuntu-no-internet.png)

## Result
One folder per VM, VMs open correctly from their new location, and the lab is ready to grow.
