# 01: Network segmentation with UniFi

[Back to overview](../README.md)

## Key concepts

- **VLAN.** A virtual LAN splits one set of physical hardware into separate networks. Each network gets a number, like VLAN 20. A small 4-byte label added to an Ethernet frame, the **802.1Q tag**, says which VLAN it belongs to.
- **Access port and trunk port.** An access port carries one VLAN for a normal device, and the switch adds and removes the label for it. A trunk carries several VLANs over one cable, with labels to tell them apart. Untagged traffic on a trunk belongs to that port's **native VLAN**.
- **Subnet.** A range of IP addresses. In `10.0.30.0/24`, the first 24 bits (`10.0.30`) name the network and the last 8 bits name the device: 256 addresses, 254 usable.
- **DHCP reservation.** The gateway always hands the same address to a given device. A static IP, by contrast, is typed into the device itself.
- **Zone-based firewall.** Each network goes into a zone, and rules say which zones can start connections to which other zones.

A small example: `10.0.30.12` and `10.0.30.40` share the same first three numbers, so they're neighbors and talk through the switch. When `10.0.20.14`, a smart TV, tries to reach `10.0.30.12`, the third number differs, so the traffic goes to the gateway. That's where the firewall checks it. I made the third number match the VLAN number so a glance at a log tells me which network it came from.

## Why I did it

My old network was flat. Smart plugs could reach my laptop, and my TV could reach my work machine. If someone took over one cheap smart device, nothing would stop them moving to the rest. I'll also run vulnerable machines in the lab later, and whatever happens there should stay there.

I replaced a TP-Link TL-SG108E switch and a TP-Link router with a **UniFi Cloud Gateway Ultra**, a **UniFi Switch Ultra 60W** (8 ports, PoE+), and a **UniFi U6+** access point. Each device now has one job: the gateway routes and filters, the switch connects wired devices, and the access point handles Wi-Fi.

At first I kept the old router as the access point, but in that mode it sent all Wi-Fi traffic out as one untagged network. That's why I bought the U6+, which can put each Wi-Fi network on its own VLAN.

![My network: modem to the UniFi gateway, trunk to the switch, then to the access point and the lab server](images/02-network-topology.png)

## Setup steps

See [firewall and switch configuration examples](config-examples.md) for the full tables.

1. **Put the new gateway in place.** I connected the modem to the gateway's WAN port and ran one trunk cable from the gateway to the switch. One cable carries every VLAN, so I don't need a separate switch for each network. I changed the default admin credentials on the network gear, since factory defaults are public.
2. **Turn off the old router's routing.** Setting it to access point mode stopped it from handing out addresses. With both devices running DHCP, devices could end up on different subnets.
3. **Create the networks.** In **Settings › Networks**, I kept Default as Main and created IoT, Homelab and Guest, each with its own /24:

   | Network | VLAN | Example subnet | What lives there |
   | --- | --- | --- | --- |
   | Main | 1 | `10.0.1.0/24` | PCs, phones, network gear |
   | IoT | 20 | `10.0.20.0/24` | Smart devices |
   | Homelab | 30 | `10.0.30.0/24` | Proxmox, TrueNAS, lab machines |
   | Guest | 40 | `10.0.40.0/24` | Visitors |

4. **Plan and reserve addresses.** Each subnet uses the same layout: `.1` gateway, `.2`–`.10` network gear, `.11`–`.50` servers, `.100` and up for DHCP. I reserved addresses for the switch, the access point, Proxmox and TrueNAS, so they're always where bookmarks and logs expect them, and every address is managed in one dashboard.
5. **Assign switch ports.** In the switch's **Port Manager**, I set the lab ports as Homelab access ports with tagged VLANs set to **Block All**. That stops a device on those ports from labeling its own traffic as another VLAN. I left the uplink port to the gateway untouched, because a mistake there cuts off everything behind the switch.
6. **Check the lab address.** The lab machine got a `10.0.30.x` address while my PC stayed on `10.0.1.x`, which confirmed the port, VLAN and DHCP settings all lined up.
7. **Create firewall zones.** New UniFi networks start in the Internal zone, and zones can reach each other by default. I moved Homelab into its own zone, then did the same for IoT and Guest. Without separate zones, the VLANs wouldn't isolate anything.
8. **Allow one-way access.** I allowed Main to start connections to Homelab and to IoT, with **Auto Allow Return Traffic** on. I can manage those devices, and they can reply, but they can't start a connection to Main.
9. **Set up Wi-Fi.** I powered the U6+ from the switch over Ethernet (PoE) and made its port a trunk carrying Main as untagged traffic (its native VLAN) and IoT and Guest as tagged traffic. I created three Wi-Fi networks (Main, IoT and Guest), kept IoT on 2.4 GHz with WPA2 for older smart devices, set Protected Management Frames to Optional, and turned on client isolation so guest devices can't reach each other.
10. **Move devices and test.** I moved the smart devices to the IoT Wi-Fi and tested connections in both directions.

| From | To | Expected | Result |
| --- | --- | --- | --- |
| Main PC | Lab machine | Reply | Passed, after fixing the host firewall |
| Lab machine | Main network | Timeout | Blocked as intended |
| Lab machine | Internet | Reply | Passed |
| Guest Wi-Fi phone | Internet | Loads | Passed |
| Guest Wi-Fi phone | Main network | Blocked | Passed, internet only |

## How it works under the hood

Take a smart plug on the IoT Wi-Fi. It sends a normal frame with no label. The U6+ knows that Wi-Fi network maps to VLAN 20, so it adds a VLAN 20 tag. The switch forwards the tagged frame up the trunk, and the gateway reads the tag to decide which zone's rules apply. The lab server sits on a Homelab access port, not a trunk, so the switch does the tagging for it and the server never sees a tag.

![A frame from a smart plug gets a VLAN 20 tag at the access point and keeps it through the switch to the gateway](images/03-tagged-frame-path.png)

The firewall is **stateful**, meaning it remembers connections it allowed:

1. My PC on Main opens the Proxmox web page. The Main-to-Homelab rule allows it, and the gateway records the connection.
2. Proxmox's replies match that record, so they get back in.
3. If Proxmox starts a new connection to my PC, there's no matching record, and the gateway drops it.

The gateway also runs DHCP (handing out addresses), DNS (looking up names) and NAT (letting every device share one public address). Every VLAN still needs to reach the gateway for DHCP and DNS, or nothing on it works.

![The gateway hands out addresses with DHCP, looks up names with DNS, and shares one public address with NAT](images/04-dhcp-dns-nat.png)

![A smart TV's packet, layer by layer, dropped by the gateway before it reaches the lab](images/06-packet-anatomy.png)

![The OSI model mapped to the parts of this network](images/05-osi-my-build.png)

## Troubleshooting / lessons learned

- **Two DHCP servers.** After I added the gateway, the old router was still handing out addresses. Devices could end up with different gateways or subnets, and printers and casting could break in ways that changed after every reboot. Fixed by putting the old router in access point mode.

  ![Two DHCP servers on one network compared with a single DHCP server](images/01-dhcp-conflict-diagram.png)

- **A ping failed even though the firewall allowed it.** My first ping from my PC to the lab timed out. Windows Firewall on the lab machine was blocking incoming ping. I allowed only ICMPv4 echo requests instead of turning the whole firewall off:

  ```console
  netsh advfirewall firewall add rule name="Allow ICMPv4 In" protocol=icmpv4:8,any dir=in action=allow
  ```

- **Unreachable server after moving a cable.** Moving the lab server to a port outside the lab VLAN made it unreachable. On an access port, the port decides the network, so I check the port's VLAN before changing firewall rules.
- **Casting across VLANs.** Casting uses mDNS, which announces devices only within one local network, so devices on different VLANs don't find each other by default.
- **A second trusted network wasn't worth it.** I first created a separate Trusted VLAN, then deleted it because moving 22 devices wasn't worth the effort. I kept Main on VLAN 1. At home I control every port; at work I'd leave VLAN 1 unused.
- **Why reservations instead of static IPs.** If DHCP hands out addresses from `.100` and I type `.120` directly into a server, the gateway doesn't know `.120` is taken and may give it to another device later. A reservation avoids that. The downside is that a server booting while DHCP is down won't get an address.

Known gaps I'd close next:

- The Main-to-Homelab rule allows any address and any port. A tighter version would allow only my PC to reach SSH (22), SMB (445) and Proxmox (8006).
- Spare switch ports are still on Main. Disabling them would keep anything plugged into them off my trusted network.
- I test these boundaries by hand. In the monitoring phase, I plan to send UniFi logs to Wazuh.

## Blog posts

- [Part 1: Networking Basics in Plain English](https://abelkiros.github.io/posts/networking-basics-plain-english/)
- [Part 2: Segmenting My Home Network with UniFi](https://abelkiros.github.io/posts/network-segmentation-unifi/)
- [Part 3: Network Segmentation Under the Hood](https://abelkiros.github.io/posts/network-segmentation-under-the-hood/)
