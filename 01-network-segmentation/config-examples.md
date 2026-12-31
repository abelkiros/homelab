# Network configuration examples

[Back to network segmentation](README.md)

> **Sanitized examples.** These tables describe my UniFi setup with example addresses. They aren't exports from the gateway.

## Address plan inside each /24

| Last number | Use | Example in Homelab |
| --- | --- | --- |
| .1 | Gateway | `10.0.30.1` |
| .2–.10 | Network gear | Reserved in UniFi |
| .11–.50 | Servers | Proxmox and TrueNAS use DHCP reservations |
| .100 and up | DHCP pool | Handed out automatically |

## Switch ports

| Port | Connected device | Native VLAN | Tagged VLANs |
| --- | --- | --- | --- |
| 1 | U6+ access point | Main (1) | IoT (20), Guest (40) |
| 2–4 | Spare | Main (1) | Block All |
| 5 | Proxmox server | Homelab (30) | Block All |
| 6–7 | Lab | Homelab (30) | Block All |
| 8 | Uplink to gateway | Trunk | All VLANs |

The spare ports being on Main is a known gap I haven't closed yet.

## Firewall zone matrix

Rows are where a connection starts. Return traffic for allowed connections comes back automatically.

| From / To | Main (Internal) | IoT | Homelab | Guest |
| --- | --- | --- | --- | --- |
| **Main (Internal)** | Same network | Allow | Allow | — |
| **IoT** | Block | Same network | Block | Block |
| **Homelab** | Block | Block | Allow | Block |
| **Guest** | Block | Block | Block | Client isolation |

IoT, Homelab and Guest can reach the internet. I didn't document a separate Main-to-Guest rule, so that cell is marked —.

## Firewall policies

| Source | Destination | Action | Why |
| --- | --- | --- | --- |
| Internal (Main) | Homelab | Allow, return traffic on | Manage Proxmox and the lab from my PC |
| Internal (Main) | IoT | Allow, return traffic on | Control smart devices without letting them reach Main |
| Homelab | Homelab | Allow | Lab machines need to talk to each other, like a future domain controller and monitoring agents |
| Homelab, IoT, Guest | External | Allow | Updates and normal internet use |
| Homelab | Gateway | Allow | DHCP and DNS |
| IoT, Homelab | Other internal zones | Block, unless listed above | Contain a compromised device |
| Guest | All internal zones | Block | Visitors only need the internet |

Both allow policies from Internal are broad: any address, any port, all protocols.
