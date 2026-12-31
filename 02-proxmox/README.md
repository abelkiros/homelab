# 02: Proxmox VE hypervisor

[Back to overview](../README.md)

## Key concepts

- **Hypervisor.** Software that runs several separate computers on one physical machine. Proxmox VE is based on Debian Linux and manages both VMs and containers from a web page (port 8006).
- **Virtual machine (VM).** Gets virtual hardware and boots its own operating system kernel. That gives stronger isolation but uses more memory. TrueNAS runs as a VM.
- **LXC container.** An isolated Linux system that shares the host's kernel. It's lighter and starts faster. Tailscale runs in a container.
- **Storage content types.** In Proxmox, each storage location is allowed to hold only certain kinds of files, like ISO images, container templates or container disks. If a type isn't enabled, that storage won't show up as an option.
- **Linux bridge.** A virtual switch inside Proxmox. Guests connect to `vmbr0` to reach the physical network.

A small example of why the choice matters: my TrueNAS VM has 8 GB of RAM, while the Tailscale container has 512 MB. Sixteen containers that size would use the same memory as one TrueNAS VM. On a single host with 32 GB, small services go into containers and the memory stays available for VMs that need a full operating system.

## Why I did it

The machine started as an HP EliteDesk 800 G5 Mini running Windows 11. I wanted one server that could host storage, a future Windows domain, and monitoring tools as separate machines. Proxmox lets me keep those apart and manage them all in one place.

The server sits on the Homelab VLAN, so the lab is separated from my personal devices.

## Setup steps

1. **Connect the machine to the lab network.** The server plugs into switch port 5, a Homelab access port. The switch puts it on VLAN 30 (`10.0.30.0/24`), so the host doesn't need its own VLAN setting.
2. **Replace Windows 11 with Proxmox VE.** In November 2026 I installed Proxmox on the machine's 250 GB NVMe drive. This lab runs Proxmox VE 9.x.
3. **Keep its address predictable.** I reserved the host's address in the UniFi gateway, so the admin page stays at the same address.
4. **Add memory.** In December I went from 16 GB to 32 GB. TrueNAS alone uses 8 GB, and the domain and monitoring VMs in later phases need room too.
5. **Add the guests.** I created the [TrueNAS SCALE VM](../03-truenas/) for storage and the [Tailscale LXC](../04-tailscale/) for remote access.
6. **Enable container storage on the host drive.** Under **Datacenter › Storage › local › Edit**, I added **Container** to the content types. That let me put the Tailscale container on the host's own drive instead of the drive that belongs to TrueNAS.

### Example inventory

| System | Type | Example placement | Resources |
| --- | --- | --- | --- |
| Proxmox VE 9.x | Host | Homelab, `10.0.30.0/24`, DHCP reservation | 32 GB RAM, 250 GB NVMe |
| TrueNAS SCALE | VM | Homelab, DHCP reservation | 2 vCPUs, 8 GB RAM, 32 GB boot disk, passed-through 1 TB USB drive |
| Tailscale on Debian 12 | Unprivileged LXC | Bridge `vmbr0`, DHCP, no VLAN tag | 1 core, 512 MB RAM, 512 MB swap, 8 GiB disk |

### Example storage layout

Sanitized example of where things are stored. The TrueNAS drive is attached to its VM directly and isn't listed as Proxmox storage.

| Storage | Location | Used for |
| --- | --- | --- |
| `local` | `/var/lib/vz` on the host's NVMe drive | TrueNAS boot disk, container templates, Tailscale container disk |
| Direct passthrough | Entire 1 TB USB drive, attached to the TrueNAS VM | TrueNAS ZFS pool only |

## How it works under the hood

The container gets no VLAN tag because the switch port already assigns one. The container sends a normal frame to `vmbr0`, the bridge passes it out through the host's network card, and the switch places it on VLAN 30. Traffic to my PC on Main goes through the UniFi gateway, which allows replies because I started the connection from Main.

VMs and containers are separated from the host in different ways. A VM boots its own kernel. An unprivileged container maps its internal root user to an ordinary user on the host, so breaking out of the container doesn't give control of Proxmox.

The host also decides which disks each guest gets. A passed-through disk is handed entirely to one VM. If the host mounts that same disk at the same time, two operating systems can write to it without knowing about each other.

## Troubleshooting / lessons learned

- **The host and TrueNAS were using the same disk.** I found this while creating the Tailscale container: the only storage offered was my external 1 TB drive. The Proxmox host had an ext4 partition on that drive mounted read-write, while the whole drive was also passed through to TrueNAS for ZFS.

  Example commands used to trace it:

  ```console
  # What storage does Proxmox know about?
  cat /etc/pve/storage.cfg

  # What's mounted, and from which device?
  findmnt

  # Which physical disks and partitions exist?
  lsblk -o NAME,SIZE,MODEL,TRAN,MOUNTPOINT
  ```

  I removed that storage from Proxmox, unmounted it, disabled the service that mounted it at boot, and checked `/etc/fstab` for leftovers. TrueNAS still showed the pool as online, and a ZFS scrub finished with 0 errors. A disk passed through to a VM shouldn't be mounted or used as storage on the host.

  The container storage dropdown was empty otherwise because I had deleted `local-lvm` earlier after following a tip from a video. Enabling the Container content type on `local` fixed that.

- **Wrong network card.** I ordered a NIC that looked like it fit the EliteDesk. The G5 takes the V1 Flex IO card and I bought the V2. I returned it, and now I check the vendor's compatibility list before buying parts.
- **Lost a drive by powering it bare.** A bare SSD short-circuited and died because I used it without an enclosure. Now a bare drive goes into an enclosure or a slot before it gets power.
- **Server unreachable after a cable move.** The switch port sets the VLAN. Checking the port comes before changing Proxmox settings.

## Blog posts

- [Building my home SOC lab](https://abelkiros.github.io/posts/building-my-home-soc/)
- [Tailscale in a Proxmox LXC](https://abelkiros.github.io/posts/tailscale-lxc-proxmox/#troubleshooting) (the storage troubleshooting section)
