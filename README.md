# homelab

The foundation of my cybersecurity homelab: a segmented UniFi network, a Proxmox server, shared storage on TrueNAS, and remote access over Tailscale.

I'm Abel Kiros, an aspiring cybersecurity analyst studying cybersecurity at Western Governors University. I work in healthcare IT. This repo covers Phase 1, the finished foundation, including the mistakes I made along the way. The longer write-ups are on [my Homelab Journey blog](https://abelkiros.github.io).

## What this shows

- **Network segmentation:** VLANs, 802.1Q trunks and access ports, DHCP planning, and a zone-based firewall tested in both directions.
- **Virtualization:** Proxmox VE running a TrueNAS VM and an unprivileged Linux container.
- **Storage and file sharing:** passing a physical disk to a VM, ZFS, and an SMB share.
- **Least privilege:** containers with limited access to the host, one-way firewall rules, and a file-share account with no admin access.
- **Remote access:** an encrypted Tailscale connection into the lab without opening ports on the router.
- **Troubleshooting:** working through each layer to find what actually failed, and checking the fix.

I use the CIA triad to judge each change: keep personal data private, stop one compromised device from changing things outside its segment, and keep services reachable.

## Architecture

![Homelab network architecture](01-network-segmentation/images/02-network-topology.png)

Solid lines show connections. The firewall on the gateway decides which networks can talk to each other: Main can start connections to the Homelab and IoT networks, but they can't start connections back to Main. Guests only get the internet.

## Phase 1: Foundation

| # | Component | What it does | Folder | Blog write-up |
| --- | --- | --- | --- | --- |
| 1 | UniFi network segmentation | Splits the home network into Main, IoT, Homelab and Guest, with firewall zones between them | [01-network-segmentation](01-network-segmentation/) | [Part 1: Basics](https://abelkiros.github.io/posts/networking-basics-plain-english/) · [Part 2: UniFi setup](https://abelkiros.github.io/posts/network-segmentation-unifi/) · [Part 3: Under the hood](https://abelkiros.github.io/posts/network-segmentation-under-the-hood/) |
| 2 | Proxmox VE | Runs the lab's virtual machines and containers on one physical machine | [02-proxmox](02-proxmox/) | [Building my home SOC lab](https://abelkiros.github.io/posts/building-my-home-soc/) · [Storage troubleshooting](https://abelkiros.github.io/posts/tailscale-lxc-proxmox/#troubleshooting) |
| 3 | TrueNAS SCALE | Central file storage on ZFS, shared over SMB | [03-truenas](03-truenas/) | [Part 1: The disk problem](https://abelkiros.github.io/posts/truenas-on-proxmox/) · [Part 2: The fix and first share](https://abelkiros.github.io/posts/truenas-on-proxmox-fixed/) |
| 4 | Tailscale in LXC | Remote access to a small container without port forwarding | [04-tailscale](04-tailscale/) | [Tailscale in a Proxmox LXC](https://abelkiros.github.io/posts/tailscale-lxc-proxmox/) |

## Roadmap

Each later phase will get its own repo.

| Phase | Project | Status |
| --- | --- | --- |
| 1 | Foundation: network segmentation, Proxmox, TrueNAS, Tailscale | Done |
| 2 | Windows Server + Active Directory: a domain controller with users, groups and group policies | Planned |
| 3 | Wazuh SIEM + Sysmon: collect logs and detect suspicious activity | Planned |
| 4 | Kali attack and detect: run attacks in the lab, find them in Wazuh, and write detections | Planned |

## Security note

Real addresses, hostnames and hardware identifiers are replaced with examples or placeholders, and switch port numbers are left out, throughout this repo, including the diagrams. The `10.x` subnets follow the same pattern as my setup but aren't my actual ranges. Every config here is a sanitized example; replace anything in `<angle brackets>` with your own values.

## License

[MIT](LICENSE)
