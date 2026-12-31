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

```mermaid
flowchart TD
    net["Internet and ISP modem"] --> gw["UniFi Cloud Gateway Ultra<br/>Routing, NAT, DHCP, DNS, zone firewall"]
    gw -->|"Trunk: all VLANs"| sw["UniFi Switch Ultra 60W<br/>8-port managed switch, PoE+"]


    sw -->|"Ethernet: Homelab access port"| pve["Mini PC running Proxmox VE 9.x<br/>Homelab · VLAN 30 · 10.0.30.0/24<br/>32 GB RAM"]
    pve --> tn["TrueNAS SCALE VM<br/>ZFS on 1 TB USB drive<br/>SMB file share"]
    pve --> ts["Tailscale<br/>Unprivileged Debian 12 LXC"]
    ts -. "Encrypted WireGuard tunnel" .- mac["Mac running Tailscale"]

    sw -->|"Trunk, PoE: Main untagged, IoT + Guest tagged"| ap["UniFi U6+ access point<br/>3 Wi-Fi networks"]
    ap -->|"Main Wi-Fi"| main
    ap -->|"IoT Wi-Fi"| iot["IoT · VLAN 20<br/>10.0.20.0/24<br/>Smart devices"]
    ap -->|"Guest Wi-Fi"| guest["Guest · VLAN 40<br/>10.0.40.0/24<br/>Visitors, internet only"]
    sw -->|"Wired"| main["Main · VLAN 1<br/>10.0.1.0/24<br/>PCs, phones, network gear"]

    classDef mainNet fill:#eff6ff,stroke:#0969da,color:#1f2328
    classDef iotNet fill:#f0fdf4,stroke:#1a7f37,color:#1f2328
    classDef guestNet fill:#faf5ff,stroke:#8250df,color:#1f2328
    classDef labNet fill:#fff8eb,stroke:#bc4c00,color:#1f2328
    class main mainNet
    class iot iotNet
    class guest guestNet
    class pve,tn,ts labNet
```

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
