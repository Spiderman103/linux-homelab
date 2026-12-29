# Troubleshooting Log

Nothing in this lab worked on the first try, and a few of my first guesses were flat-out wrong. This is every real problem I ran into, what I saw, what I thought it was, what it actually was, and how I fixed it. They're in the order they happened.

| # | Problem | What it actually was |
|---|---|---|
| 1 | `virsh net-list` came back empty | Wrong libvirt connection (session vs system) |
| 2 | Permission errors and a service showing `inactive (dead)` | Forgot `sudo`, plus socket activation |
| 3 | Kali: "No bootable device" | The imported "disk" was a renamed `.7z` archive |
| 4 | Kali disk gone after deleting a VM | "Delete associated storage files" was checked |
| 5 | Ubuntu ISO checksum mismatch | The download saved an empty file |
| 6 | Ubuntu installer: "did not discover any disks" | The installer ISO was attached as the hard drive |
| 7 | Metasploitable 2 had no network interface | The virtual NIC was too new for its old kernel |

---

## 1. `virsh net-list --all` came back empty

**What I saw**
```
 Name   State   Autostart   Persistent
----------------------------------------
```

At first it looked like my network just wasn't there. But I'd already confirmed `default` should exist, so an empty list pointed at something else: I was talking to the wrong libvirt connection. Run as a normal user, `virsh` can connect to your personal "session" instance, and the `default` network lives in the **system** instance (`qemu:///system`).

I made it harder on myself in two ways:
- I typed `qemu://system` with two slashes and got `invalid URI qemu://system (maybe you want qemu:///system)`. The format is `qemu://<host>/system`, and the host is empty on a local machine, so it takes three slashes.
- My shell is fish, not bash. The `.bashrc` commands I was following don't work in fish, and `source ~/.bashrc` threw errors on bash-only syntax.

**Fix**
```fish
set -Ux LIBVIRT_DEFAULT_URI qemu:///system
virsh net-list --all
```
`-U` makes the variable universal in fish, so it survives new terminals and reboots.

**Takeaway:** before deciding something is missing, check which connection the tool is actually using. And check which shell you're in before copying config commands.

---

## 2. Permission errors and a service that looked dead

A couple of small ones, but they threw me off for a minute.

- `usermod -aG libvirt $USER` failed with `cannot lock /etc/passwd`. Changing group membership needs root, so I just forgot `sudo`.
- `systemctl status libvirtd.service` showed `inactive (dead)` right after I enabled it, which looked like a failure. The log said otherwise: a clean exit (`status=0/SUCCESS`) and `TriggeredBy: libvirtd.socket`. libvirt uses socket activation, so it starts when something connects and shuts itself down after sitting idle. It wasn't broken.
- Two warnings in the log were harmless: `Libvirt doesn't support VirtualBox API version` and `Cannot find 'dmidecode'`. Installing `dmidecode` cleared the second one.

**Fix**
```bash
sudo usermod -aG libvirt $USER
sudo pacman -S dmidecode
```
Then log out and back in so the group change applies.

**Takeaway:** read the exit code and what triggers a service before calling it broken.

---

## 3. Kali: "Boot failed: not a bootable disk / No bootable device"

This is the one that taught me the most.

**What I saw**
```
Booting from Hard Disk...
Boot failed: not a bootable disk

No bootable device.
```

**What I thought it was (and I was wrong):** a firmware problem. I figured the VM needed UEFI instead of BIOS, so I installed `edk2-ovmf` and recreated the VM with UEFI. All I got was a boot menu listing network boot entries and a generic "UEFI Misc Device." Same failure on both firmwares, and that's what finally told me the firmware wasn't the issue. The disk itself had nothing bootable on it.

**What it actually was**
```bash
sudo qemu-img info /var/lib/libvirt/images/kali.qcow2
# file format: raw
# virtual size: 3.63 GiB

file /var/lib/libvirt/images/kali.qcow2
# 7-zip archive data, version 0.4
```
The "disk" was the downloaded `.7z` archive with a new name. The real extracted disk (`kali-linux-2026.3-qemu-amd64.qcow2`, about 16 GB) was still sitting in my Downloads folder. I had moved the archive instead of the extracted image.

**Fix:** extracted the archive, ran `qemu-img info` on the extracted file to confirm `file format: qcow2`, moved that file into `/var/lib/libvirt/images/`, and recreated the VM with the default firmware. It booted.

**Takeaway:** check what a file really is with `file` and `qemu-img info` before trusting its name. Also, virt-manager locks the firmware setting once a VM exists, so firmware has to be picked during setup.

---

## 4. Kali disk gone after deleting a VM

**What I saw:** after removing the old VM and trying to re-import, the Kali disk wasn't in the images folder or my Downloads folder. `ls -lh /var/lib/libvirt/images/` printed `total 0`.

**What happened:** virt-manager's delete dialog has a **"Delete associated storage files"** checkbox, and I'd left it checked. It deleted the disk file right along with the VM. Honestly, that dialog makes it easy to blur "delete the VM" and "delete its disk" into one action.

**Fix:** redownloaded the Kali QEMU image, verified the SHA-256, extracted it, checked it with `qemu-img info`, and moved it into place.

**Takeaway:** leave that checkbox off unless I really want the disk gone, and keep the original download until the VM works.

---

## 5. Ubuntu ISO checksum didn't match

**What I saw**
```
e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855
```

My first thought was that the file was corrupted or tampered with. It wasn't. That hash is the SHA-256 of an **empty file**, which means the download had silently saved zero bytes.

**Fix:** deleted the empty file, redownloaded, and compared against the published hash for the exact filename (`ubuntu-26.04.1-live-server-amd64.iso`). It matched.

**Takeaway:** that specific hash means "nothing was downloaded," not "something sketchy is going on." Also, match the hash to the exact filename and version, because Ubuntu's checksum list covers several ISOs.

---

## 6. Ubuntu installer: "Block probing did not discover any disks"

**What I saw**
```
Guided storage configuration
Block probing did not discover any disks. Unfortunately this means that
installation will not be possible.
```

I worried about this one a little, since it sounded like the installer couldn't find any drive at all. The answer was in the VM's hardware list. The only disk, "VirtIO Disk 1", had a source path that was the **Ubuntu ISO itself** (2.73 GiB). The wizard had attached the installer as a hard drive and never created a blank disk to install onto, so the installer had nowhere to go.

**Fix**
1. Removed that device without deleting the ISO file.
2. Re-added the ISO as a SATA CD-ROM.
3. Added a new 20 GiB VirtIO disk as the install target.
4. Put the CD-ROM first in the boot order.

After that, the installer showed `/dev/vda` at 20.000G and the install went through.

**Takeaway:** read the hardware list instead of guessing. It also settled a worry I had, because `/dev/vda` is a virtual disk, so the installer could never see my real NVMe drive.

---

## 7. Metasploitable 2 had no network interface

**What I saw:** `ifconfig` showed only the loopback interface (`lo`, 127.0.0.1). There was no `eth0` at all.

**What I think was going on:** the VM's emulated NIC was `e1000e`, and Metasploitable 2 runs a very old Linux kernel. My best explanation is that it has no driver for that newer virtual card, so the OS never saw a network card. I didn't confirm that against the kernel's driver list, but the fix worked. The older `e1000` model wasn't in virt-manager's dropdown either, so I couldn't just pick it.

**Fix:** edited the interface model in the VM's XML from `e1000e` to `e1000`:
```bash
virsh destroy metasploitable2
env EDITOR=nano virsh edit metasploitable2
```
After that, `eth0` showed up and picked up a `192.168.100.x` address from the `lab` network.

**Confirmation**
```bash
virsh domiflist metasploitable2
```
One interface, source `lab`, model `e1000`.

**Takeaway:** when you're running old software, match the emulated hardware to what that old OS understands. And check the third number of the IP (`100` vs `122`) before running anything against a vulnerable VM. It tells you which network the machine is really on.

---

## Habits I picked up

- Run `qemu-img info` and `file` on a disk image before building a VM around it.
- Verify downloads with `sha256sum`, and recognize the empty-file hash above.
- Use `virsh domiflist <vm>` to confirm which network each VM is on.
- Take a snapshot of a clean state before testing anything.
- Read the exact error message before trying a fix.
