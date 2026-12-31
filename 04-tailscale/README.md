# 04: Tailscale remote access in an unprivileged LXC

[Back to overview](../README.md)

## Key concepts

- **Tailnet.** A private network managed by Tailscale. Each device you sign in gets an address written here as `100.x.x.x`.
- **WireGuard.** The VPN protocol Tailscale uses to encrypt traffic between devices. Tailscale adds sign-in, addresses, connection setup and access rules on top.
- **Unprivileged container.** Root inside the container is mapped to an ordinary user on the Proxmox host. The trade-off is that the container can't use host devices unless you give it access.
- **TUN device.** A virtual network card whose other end is a program instead of a cable. Tailscale uses `/dev/net/tun` to create its interface, `tailscale0`.
- **MagicDNS.** Lets devices on the tailnet reach each other by name instead of by address.
- **Tailscale SSH.** Lets Tailscale decide who can open a shell based on their tailnet identity, without copying SSH credentials between machines.

A small example: my Mac sends a ping to `remote-access`. MagicDNS turns that name into the container's `100.x.x.x` address. The Mac encrypts the packet and sends it over the internet to the container, which decrypts it and replies. I didn't open or forward any ports on my home gateway.

## Why I did it

I wanted to reach the lab when I'm away from home without exposing services to the internet. I put Tailscale in its own container because a container is the right size for one small networking service. I kept it unprivileged so that if something broke out, it wouldn't be root on the hypervisor. I gave the container 512 MB of RAM.

## Setup steps

The commands below are sanitized examples based on my build, with `remote-access` as an example container name.

1. **Download a container template.** In Proxmox, under **local › CT Templates › Templates**, I downloaded the Debian 12 standard template and waited for **TASK OK**. Nothing can be created from a template that isn't on the server.
2. **Create the container without starting it.** I checked **Unprivileged container**, set an admin credential stored in my password manager, and left **Start after created** unchecked. The TUN device has to be added before the first boot, because a device change won't apply to a running container.

   | Setting | Example value |
   | --- | --- |
   | Container ID | `<CT_ID>` |
   | Container name | `<container-name>` (example: `remote-access`) |
   | Disk | 8 GiB on `local` |
   | CPU and memory | 1 core, 512 MB RAM, 512 MB swap |
   | Network | Bridge `vmbr0`, DHCP, no VLAN tag, firewall on |
   | DNS | Use host settings |

   I also enabled nesting (`nesting=1`) under **Options**.

3. **Pass through the TUN device.** From the Proxmox host shell:

   ```console
   pct set <CT_ID> --dev0 /dev/net/tun
   pct start <CT_ID>
   pct enter <CT_ID>
   ```

   Then, inside the container, I checked that the device was there:

   ```console
   ls -l /dev/net/tun
   ```

   Giving the container this one device is enough. It doesn't need to be a privileged container.

4. **Install Tailscale.** A fresh Debian template doesn't include `curl`, so I installed it first, then used Tailscale's official installer:

   ```console
   apt update && apt install -y curl
   curl -fsSL https://tailscale.com/install.sh | sh
   ```

5. **Join the tailnet.**

   ```console
   tailscale up --ssh
   ```

   The command prints a sign-in link. I opened it in a browser and approved the device with my Tailscale account. `--ssh` turns on Tailscale SSH.

6. **Keep the server connected.** Tailscale device registrations expire after 180 days by default. That's useful for laptops and phones, but a server with nobody in front of it would silently drop off. In the Tailscale admin console I disabled expiry for this container.
7. **Update and start on boot.** I ran `apt upgrade -y`, set the container's **Start at boot** option to Yes in Proxmox, and rebooted. After the reboot, `tailscale status` showed it had reconnected on its own. Without that option, a power cut would leave remote access down until someone started the container by hand.
8. **Test from my Mac.**

   ```console
   ping -c 4 remote-access
   ssh -l root remote-access
   ```

   All four pings got replies. On the first SSH connection I compared the fingerprint with the one Proxmox showed when it created the container, and then approved an extra browser check from Tailscale.

9. **Do some real admin work remotely.** Over that SSH session I refreshed and upgraded the packages, which confirmed I could manage the container over Tailscale.

## How it works under the hood

When the Tailscale background service, `tailscaled`, starts, it opens `/dev/net/tun` and asks the kernel to create a new network interface. It names that interface `tailscale0`. If the service stops, the interface and its routes go away.

When a program in the container sends data to a tailnet address:

1. The kernel looks up the route and sends the packet to `tailscale0`.
2. `tailscaled` reads the packet, encrypts it with WireGuard, and sends it out through the container's normal network connection.
3. The receiving device's `tailscaled` decrypts it and passes it to its own network stack.
4. The program that sent the data doesn't need to know a VPN was involved.

Creating the interface needs two things: the device file and permission to manage the container's own network settings. An unprivileged container already has the second one, so adding the device file closes the gap.

For SSH, `tailscaled` itself handles connections coming in over the tailnet. It checks which tailnet device is connecting, and in check mode it also asks for a fresh approval in the browser.

My ping test showed the connection setup happening: the first reply took about 86 ms, and the next ones took about 6 ms once the devices found a direct path.

Tailscale can also run in userspace mode without a TUN device, but then apps have to connect through a proxy. On my own host, passing through the device is simpler.

## Troubleshooting / lessons learned

- **Empty template list.** My first attempt failed because I hadn't actually downloaded the Debian template. Downloading it and waiting for TASK OK fixed it.
- **Only the TrueNAS disk was offered for container storage.** `local` wasn't allowed to hold container disks, and the storage that was offered belonged to TrueNAS. I enabled containers on `local` and removed the host's access to the TrueNAS disk. See [02-proxmox](../02-proxmox/README.md#troubleshooting--lessons-learned).
- **The SSH session looked frozen.** I copied a command along with its formatting: backticks and a comma. The Mac shell ran the command but captured its output. The connection had actually worked. This can be fixed by pressing Ctrl + C (or opening a new terminal) and typing only the command.
- **`/dev/net/tun` missing.** Check that the change was made to the right container ID, then fully stop and start the container.
- **No prompt after authentication.** If Tailscale says authentication succeeded but the prompt doesn't appear, press Enter once.

Current limitation: among the lab servers, only this container is on Tailscale; the Proxmox host itself isn't. Reaching the Proxmox web page from outside would need this container to act as a subnet router, or Tailscale installed on the host itself. That's parked for later, along with tighter Tailscale access rules.

## Blog post

- [Tailscale in a Proxmox LXC](https://abelkiros.github.io/posts/tailscale-lxc-proxmox/)
