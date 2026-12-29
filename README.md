# Cybersecurity Home Lab

A virtual security lab running on a single Arch Linux laptop: a Kali Linux attacker, an Ubuntu server, and an intentionally vulnerable target, connected through a NAT network and a fully isolated lab network.

![Network diagram](docs/network-diagram.png)

## Overview

The lab runs entirely on one machine using KVM, QEMU, and libvirt. It has three virtual machines and two virtual networks. The vulnerable target sits on a network with no route to the internet or any physical network, so offensive tools can be used against it safely.

## What's in the lab

| Virtual Machine | Role | Operating System | Networks |
|---|---|---|---|
| Kali Linux | Attacker | Kali Linux 2026.3 (prebuilt QEMU image) | `default` (NAT) and `lab` |
| Ubuntu Server | Normal server, future defender box | Ubuntu Server 26.04.1 LTS | `lab`, plus a NAT interface for installs and updates |
| Metasploitable 2 | Intentionally vulnerable target | Metasploitable 2 | `lab` only |

| Network | Type | Range | Purpose |
|---|---|---|---|
| `default` | NAT | 192.168.122.0/24 | Internet access through the host, for updates and downloads |
| `lab` | Isolated | 192.168.100.0/24 | Attacker and target traffic. No uplink. |

**Host stack:** Arch Linux (dual-boot with Windows, no bootloader or partition changes), KVM, QEMU, libvirt 12.10.0, virt-manager, `virsh`, and dnsmasq for DHCP. Disk images use the qcow2 format.

## How the network works

The `default` network is NAT. VMs on it can reach the internet through the host, the same way devices behind a home router do, but nothing outside can start a connection in. The `lab` network is isolated. It has no uplink, so VMs on it can only talk to each other and the host.

Kali is attached to both networks because it needs updates and it needs to reach the targets. Metasploitable 2 is attached to `lab` only, so the vulnerable machine has no way out.

## Security and isolation

- Metasploitable 2 has one network interface, on `lab`.
- `lab` has no uplink. `virsh net-dumpxml lab` shows no `<forward>` element, which is what makes a libvirt network isolated.
- No VM is bridged to a physical Wi-Fi or Ethernet network.
- All scanning and testing stays inside `192.168.100.0/24`, and every system involved is a VM in this lab.
- Snapshots provide a clean state to restore after testing.

## Setup summary

1. **Host:** Confirmed CPU virtualization support, installed the KVM/QEMU/libvirt stack, enabled `libvirtd`, and added the user to the `libvirt` group.
2. **Networks:** Enabled the built-in `default` NAT network and created the isolated `lab` network with DHCP.
3. **Kali:** Downloaded the official QEMU image, verified the SHA-256 checksum, extracted it, checked the disk with `qemu-img info`, and imported it with two network interfaces.
4. **Ubuntu Server:** Verified the LTS ISO, installed it onto a 20 GiB virtual disk, and attached it to `lab`.
5. **Metasploitable 2:** Downloaded it from Rapid7, converted the VMDK disk to qcow2, and attached it to `lab` only.

Commands and settings are in [docs/setup-notes.md](docs/setup-notes.md).

## Verification

| Check | Command | Expected result |
|---|---|---|
| Both networks are running | `virsh net-list --all` | `default` and `lab` both active |
| Lab is isolated | `virsh net-dumpxml lab` | No `<forward>` element |
| Target is only on `lab` | `virsh domiflist metasploitable2` | One interface, source `lab` |
| Kali has both interfaces | `ip -br a` (in Kali) | One address in 192.168.122.x and one in 192.168.100.x |
| VMs can reach each other | `ping -c 3 <lab IP>` (from Kali) | Replies from Ubuntu Server |
| Target is reachable | `nmap -sV <lab IP>` (from Kali) | Host reported as up |

## Issues and fixes

| Problem | Cause | Fix |
|---|---|---|
| `virsh` showed no networks | Connected to the user session instead of the system instance | Set `LIBVIRT_DEFAULT_URI` to `qemu:///system` |
| Kali VM: "No bootable device" | The imported file was the downloaded `.7z` archive, renamed | Extracted the archive, confirmed `file format: qcow2` with `qemu-img info`, and imported the real image |
| Kali disk removed with the VM | "Delete associated storage files" was checked in the delete dialog | Redownloaded and verified the image |
| Ubuntu ISO checksum mismatch | The download saved an empty file | Redownloaded and matched the published hash |
| Ubuntu installer found no disks | The installer ISO was attached as the hard drive | Attached the ISO as a CD-ROM and added a 20 GiB virtual disk |
| Metasploitable 2 had no network interface | The `e1000e` virtual NIC was most likely unsupported by its old kernel | Changed the NIC model to `e1000` |

Symptoms, diagnosis, and fixes in full: [docs/troubleshooting-log.md](docs/troubleshooting-log.md).

**Known limitations**
- virt-manager can't change a VM's firmware after the VM is created, and XML editing stays off until it's enabled in Preferences.
- Metasploitable 2 dates back to 2012. It covers fundamentals like scanning, service enumeration, and Metasploit, but not modern attack techniques.

## Status

- [x] Virtualization stack installed and verified
- [x] NAT and isolated networks created
- [x] Kali deployed and updated
- [x] Ubuntu Server deployed
- [x] Metasploitable 2 deployed on the isolated network
- [x] VM-to-VM connectivity verified
- [x] Nmap run from Kali against Metasploitable, host confirmed up
- [ ] Full service enumeration (`nmap -sV -p-`) and a write-up of what's exposed
- [ ] Exploit one Metasploitable service from Kali and document it
- [ ] Defender side: watch SSH and web logs on Ubuntu while Kali scans it
- [ ] Add a Windows evaluation VM

## Repo contents

```
.
├── README.md
├── .gitignore
├── docs/
│   ├── network-diagram.png
│   ├── network-diagram.svg
│   ├── setup-notes.md
│   └── troubleshooting-log.md
└── screenshots/
```

Disk images, ISOs, and archives are blocked by `.gitignore`, so none of the large files are stored here.

## Screenshots

| What it shows | Screenshot |
|---|---|
| All three VMs in virt-manager | ![VMs](screenshots/01-virt-manager-vms.png) |
| Both virtual networks active | ![Networks](screenshots/02-virsh-net-list.png) |
| The lab network has no uplink | ![Isolation](screenshots/03-lab-network-no-forward.png) |
| Kali with both interfaces | ![Kali interfaces](screenshots/04-kali-ip-addresses.png) |
| Kali pinging Ubuntu across `lab` | ![Ping](screenshots/05-kali-ping-ubuntu.png) |
| Nmap scan of Metasploitable | ![Nmap](screenshots/06-nmap-metasploitable.png) |

## Disclaimer

This lab is for learning on my own machines only. The vulnerable VM should never be connected to a real network, and these tools shouldn't be used on anything you don't own or have permission to test.

## References

- Kali Linux: [Import a Pre-Made QEMU VM](https://www.kali.org/docs/virtualization/import-premade-qemu/) and [Downloads](https://www.kali.org/get-kali/)
- Rapid7: [Metasploitable 2](https://docs.rapid7.com/metasploit/metasploitable-2/) and the [Exploitability Guide](https://docs.rapid7.com/metasploit/metasploitable-2-exploitability-guide/)
- Ubuntu: [Server Download](https://ubuntu.com/download/server) and [Release Checksums](https://releases.ubuntu.com/26.04/)
- Arch Wiki: [virt-manager](https://wiki.archlinux.org/title/Virt-manager)
- OWASP: [Metasploitable 2 entry](https://vwad.owasp.org/app/metasploitable-2/), which has guidance on keeping it away from hostile networks
