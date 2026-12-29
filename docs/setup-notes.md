# Setup Notes

Commands and settings used to build the lab. The host is Arch Linux running the fish shell. Swap in your own filenames and paths where they differ.

## Contents

1. [Check virtualization support](#1-check-virtualization-support)
2. [Install the virtualization stack](#2-install-the-virtualization-stack)
3. [Start libvirt and set up access](#3-start-libvirt-and-set-up-access)
4. [Create the networks](#4-create-the-networks)
5. [Kali Linux](#5-kali-linux-prebuilt-qemu-image)
6. [Ubuntu Server](#6-ubuntu-server-installed-from-iso)
7. [Metasploitable 2](#7-metasploitable-2)
8. [Verification checklist](#8-verification-checklist)
9. [Snapshots](#9-snapshots)
10. [Gotchas](#10-gotchas)

---

## 1. Check virtualization support

```bash
lscpu | grep -i virtualization
ls /dev/kvm
```

- Look for VT-x (Intel) or AMD-V.
- `/dev/kvm` should exist.
- If virtualization is missing, enable it in BIOS/UEFI (the setting is usually called Intel Virtualization Technology or SVM Mode).

## 2. Install the virtualization stack

```bash
sudo pacman -Syu qemu-desktop libvirt virt-manager dnsmasq iptables-nft 7zip dmidecode edk2-ovmf
```

| Package | What it does |
|---|---|
| `qemu-desktop` | Emulates the VM hardware and runs each VM |
| `libvirt` | Manages VMs, networks, and storage |
| `virt-manager` | Graphical front end for libvirt |
| `dnsmasq` | Hands out DHCP addresses on the virtual networks |
| `iptables-nft` | Firewall rules for VM networking |
| `7zip` | Extracts the Kali download |
| `dmidecode` | Clears a harmless libvirt warning |
| `edk2-ovmf` | UEFI firmware for VMs that need it |

If pacman asks to replace `iptables` with `iptables-nft`, read the prompt and confirm only if nothing else depends on it.

## 3. Start libvirt and set up access

```bash
sudo systemctl enable --now libvirtd.service
sudo usermod -aG libvirt $USER
```

Log out and back in so the group change applies, then confirm:

```bash
groups
```

Point `virsh` at the system connection. Without this, `virsh` uses the per-user session and shows no networks.

```fish
# fish
set -Ux LIBVIRT_DEFAULT_URI qemu:///system
```

```bash
# bash or zsh: add this line to ~/.bashrc or ~/.zshrc
export LIBVIRT_DEFAULT_URI='qemu:///system'
```

Note that `libvirtd` can show `inactive (dead)` when idle. It uses socket activation, so it starts on demand and stops itself when unused.

## 4. Create the networks

Start the built-in NAT network:

```bash
virsh net-start default
virsh net-autostart default
```

Create the isolated lab network in virt-manager:

1. Edit → Connection Details → Virtual Networks → `+`
2. Name: `lab`
3. Mode: **Isolated**
4. IPv4: `192.168.100.0/24`, DHCP enabled
5. Finish, then confirm it's active and set to autostart

Verify both networks and confirm `lab` is isolated:

```bash
virsh net-list --all
virsh net-dumpxml lab
```

`net-list` should show `default` and `lab` as active. `net-dumpxml` should contain **no `<forward>` element**.

## 5. Kali Linux (prebuilt QEMU image)

**Download and verify**

1. Download the QEMU (amd64) image from https://www.kali.org/get-kali/.
2. Compare the file's SHA-256 to the hash listed on the download page:

```bash
sha256sum kali-linux-*-qemu-amd64.7z
```

**Extract and check the disk before moving it**

```bash
7z x kali-linux-*-qemu-amd64.7z
qemu-img info kali-linux-*-qemu-amd64.qcow2
```

The output must say `file format: qcow2` with a virtual size in the tens of gigabytes. Then move the extracted `.qcow2` (not the `.7z`) into libvirt's image folder:

```bash
sudo mv kali-linux-*-qemu-amd64.qcow2 /var/lib/libvirt/images/kali.qcow2
ls -lh /var/lib/libvirt/images/
```

**Create the VM**

1. virt-manager → File → New Virtual Machine → Import existing disk image
2. Disk: `/var/lib/libvirt/images/kali.qcow2`
3. OS: Generic Linux 2024 (or Debian)
4. Memory 4096 MB and 2 CPUs (2048 MB works if RAM is tight)
5. Name: `kali`
6. Check **Customize configuration before install**
7. Leave firmware on the default
8. NIC 1 → `default` (NAT). Add Hardware → Network → `lab` (Isolated)
9. Begin Installation

**First boot (inside Kali)**

```bash
passwd
sudo apt update && sudo apt full-upgrade -y
sudo reboot
```

Run `ip -br a` afterward. Kali should have one address in `192.168.122.x` and one in `192.168.100.x`.

## 6. Ubuntu Server (installed from ISO)

**Download and verify**

1. Download the LTS server ISO from https://ubuntu.com/download/server.
2. Compare its SHA-256 against the published list for that exact filename at https://releases.ubuntu.com/26.04/.

```bash
sha256sum ubuntu-26.04.1-live-server-amd64.iso
```

If the hash is `e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855`, the download saved an empty file. Delete it and download again.

```bash
sudo mv ubuntu-26.04.1-live-server-amd64.iso /var/lib/libvirt/images/
```

**Create the VM**

1. virt-manager → File → New Virtual Machine → Local install media (ISO)
2. Select the ISO
3. Memory 2048 MB, 2 CPUs, 20 GiB disk
4. Name: `ubuntu-server`
5. Check **Customize configuration before install**
6. Confirm the hardware list has the ISO as a **CD-ROM** and a **separate blank 20 GiB disk**. If the only disk points at the ISO, remove it, add the ISO as a SATA CD-ROM, and add a new disk
7. NIC on `default` (NAT) for the install
8. Begin Installation

**Installer choices**

- Defaults for language, keyboard, and mirror
- Storage: use the entire disk (the virtual `/dev/vda`)
- Set a server name, username, and password
- Install the OpenSSH server
- Skip the featured snaps
- Reboot when it finishes

If it boots back into the installer after the reboot, power it off, open Boot Options, and put the disk above the CD-ROM.

**After install**

```bash
sudo apt update && sudo apt upgrade -y
sudo poweroff
```

With the VM off, add a second NIC: Add Hardware → Network → `lab`. Start it, run `ip -br a`, and note the `192.168.100.x` address. From Kali:

```bash
ping -c 3 192.168.100.X
```

## 7. Metasploitable 2

**Download**

Get Metasploitable 2 from Rapid7's official page: https://docs.rapid7.com/metasploit/metasploitable-2/. Confirm the file is about 800 MB, not zero bytes, then unzip it.

```bash
7z x metasploitable-linux-2.0.0.zip
ls -R Metasploitable2-Linux
```

**Convert the disk to qcow2**

```bash
sudo qemu-img convert -f vmdk -O qcow2 Metasploitable2-Linux/Metasploitable.vmdk /var/lib/libvirt/images/metasploitable2.qcow2
qemu-img info /var/lib/libvirt/images/metasploitable2.qcow2
```

The output must say `file format: qcow2`.

**Create the VM**

1. virt-manager → File → New Virtual Machine → Import existing disk image
2. Disk: `/var/lib/libvirt/images/metasploitable2.qcow2`
3. OS: Generic Linux 2024, Memory 1024 MB, 1 CPU
4. Name: `metasploitable2`
5. Check **Customize configuration before install**
6. Disk bus: **SATA**
7. Network: **one NIC, source `lab` only**. Never `default`, never bridged
8. NIC model: **`e1000`**
9. Leave firmware on the default BIOS
10. Begin Installation

**If `ifconfig` shows only `lo`**, the NIC model is too new for the old kernel. Power the VM off and change the model in the XML:

```bash
virsh destroy metasploitable2
env EDITOR=nano virsh edit metasploitable2
```

Under `<interface>`, change `<model type='e1000e'/>` to `<model type='e1000'/>`, then save. In nano that's Ctrl+O, Enter, Ctrl+X.

**Confirm the network**

```bash
virsh domiflist metasploitable2
```

It should list one interface on `lab` with model `e1000`. Inside the VM, `ifconfig eth0` should show a `192.168.100.x` address. If the third number is `122`, the VM is on the wrong network. Shut it down and fix it before doing anything else.

## 8. Verification checklist

```bash
virsh net-list --all              # default and lab both active
virsh net-dumpxml lab             # no <forward> element
virsh domiflist metasploitable2   # one NIC, source: lab
ip -br a                          # run inside each VM
ping -c 3 192.168.100.X           # from Kali to Ubuntu
nmap -sV 192.168.100.X            # from Kali to Metasploitable
```

Only scan addresses in `192.168.100.0/24`. The host also sits on `lab` (typically at `192.168.100.1`), so don't aim exploit tools at that address.

## 9. Snapshots

Power the VM off, then in virt-manager: View → Snapshots → `+`. Name them by state, for example:

- `clean-kali`
- `clean-ubuntu`
- `clean-target`

Snapshots save VM state, not pictures. Roll back to the clean snapshot after testing. Internal snapshots need qcow2 disks, which is why every disk in this lab is qcow2.

## 10. Gotchas

- **Delete dialog:** removing a VM with "Delete associated storage files" checked also deletes its disk. Leave it unchecked unless the disk should go.
- **Firmware:** virt-manager locks it after the VM is created. Choose it during setup under Customize configuration.
- **XML editing:** off by default in virt-manager. Turn it on in Edit → Preferences, or use `virsh edit`.
- **Moving files:** always run `qemu-img info` and `file` on a disk before moving it into `/var/lib/libvirt/images/`. A renamed archive looks like a disk but won't boot.
- **Shell syntax:** `export` and `.bashrc` commands don't apply to fish. Use `set -Ux` instead.
- **Group changes:** `usermod -aG libvirt` doesn't apply until you log out and back in.
