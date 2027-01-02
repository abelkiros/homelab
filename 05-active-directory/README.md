# 05: Active Directory domain controller on Windows Server 2022 (Phase 2, Part 1)

[Back to overview](../README.md)

## Summary

- **What I built:** a Windows Server 2022 (Server Core) VM on Proxmox, renamed DC01, with a static IP, Remote Desktop, and the AD DS role.
- **What I did:** promoted it to the first domain controller of a new forest, `ad.lab.home.arpa` (short name LAB), with DNS on the same server.
- **The catch:** the first promotion failed on a weak Safe Mode password. Nothing changed, and the retry worked.

The full walkthrough is on my blog: [Active Directory Part 1: Windows Server 2022 Domain Controller Build](https://abelkiros.github.io/posts/active-directory-domain-controller-server-2022/). Domain names and IP addresses here are examples.

## Skills demonstrated

- **Proxmox VM setup:** built VM 101 (2 vCPU, 4 GB RAM, 50 GB disk, e1000 NIC) on the Homelab VLAN and installed Windows Server 2022 (Server Core).
- **Windows Server Core administration:** configured the server entirely from PowerShell, with no GUI.
- **Static IP configuration:** checked that the address didn't respond to ping, removed the old DHCP route, and set 192.168.x.10/24 with New-NetIPAddress.
- **Remote access:** enabled RDP with a registry change and a firewall rule, then connected with mstsc.
- **Active Directory deployment:** installed the AD DS role and promoted DC01 to a new forest, which created the AD-integrated DNS zone for the domain.
- **Verification:** confirmed the domain and NetBIOS name with Get-ADDomain, and confirmed the new FQDN in the RDP certificate.
- **DNS configuration:** pointed DC01 at itself, set the router as a DNS forwarder, and tested A, SRV and internet lookups.
- **Domain naming:** chose a `home.arpa` domain (RFC 8375) and set an explicit NetBIOS name.
- **Troubleshooting:** fixed a parameter typo, a registry path with a stray space, a failed RDP login, and a failed promotion prerequisite check.

## Key concepts

- **Domain.** A group of computers and users managed from one place, with one shared set of accounts and rules.
- **Forest.** The outermost container and the real security boundary. It can hold more than one domain.
- **Domain controller (DC).** A Windows Server running Active Directory Domain Services (AD DS). It holds a writable copy of the domain database, NTDS.dit, and acts as the Key Distribution Center for Kerberos.
- **Organizational unit (OU).** A folder inside a domain, used to group users, computers and groups and to apply Group Policy or delegate admin rights.
- **NetBIOS name.** The short, older-style domain name, up to 15 characters. Here it's LAB, so logins look like `LAB\Administrator`.
- **DNS.** Computers find domain controllers through SRV records, so AD depends on DNS.
- **SYSVOL.** The shared folder on every domain controller that holds Group Policy files and logon scripts.
- **DSRM password.** The Directory Services Restore Mode password, set when the forest is created, for signing in to a local repair mode when Active Directory won't start.

## Why I did it

I wanted my homelab to have a domain controller that manages accounts centrally. With Active Directory, there's one list that every computer trusts, so you sign in once with one account, and IT manages access from one place. This is the first step of Phase 2; users, groups and Group Policy come next.

## Setup steps

See [PowerShell commands](config-examples.md) for every command in order.

1. **Create the VM and install Server Core.** I used the Windows Server 2022 180-day evaluation ISO and created VM 101 on Proxmox node pve (2 vCPU, 4 GB RAM, 50 GB disk). I installed it without Desktop Experience, so everything is done in PowerShell.
2. **Check networking.** `Get-NetIPConfiguration` showed a DHCP address, 192.168.x.200, with the router at 192.168.x.1 as gateway and DNS.
3. **Set a static IP.** I pinged 192.168.x.10 to check that nothing answered, removed the default route DHCP had handed out, and set 192.168.x.10/24 with gateway 192.168.x.1. A domain controller needs a static IP because every domain-joined computer needs a predictable address for its DNS server.

   ![Diagram comparing static IP and DHCP](images/ad-concept-static-vs-dhcp.png)

4. **Rename the server to DC01.** I renamed it with `Rename-Computer -NewName DC01 -Restart`, and after the reboot `hostname` printed DC01.
5. **Enable Remote Desktop.** I set the `fDenyTSConnections` registry value to 0 and enabled the Remote Desktop firewall rules, which open TCP port 3389.
6. **Connect over Remote Desktop.** From my Windows PC I connected to 192.168.x.10 with `mstsc` as `DC01\Administrator`. Remote Desktop lets me copy and paste commands, which the Proxmox console can't do.
7. **Install the AD DS role.** `Install-WindowsFeature AD-Domain-Services -IncludeManagementTools` installed the software. Promotion is a separate step.
8. **Promote to a domain controller.** I ran `Install-ADDSForest` with the domain `ad.lab.home.arpa`, NetBIOS name LAB, and `-InstallDns`. The first attempt failed because the DSRM password was too weak. I reran the same command with a stronger password, and the server rebooted as a domain controller. After promotion, the login is `LAB\Administrator`, with the same regular Administrator password.

   ![RDP certificate showing DC01.ad.lab.home.arpa](images/19-step8-rdp-cert-fqdn.png)

9. **Verify the domain.** `Get-ADDomain` returned DNSRoot `ad.lab.home.arpa` and NetBIOSName LAB.
10. **Point DNS at itself.** I pointed DC01's DNS client at its own address, 192.168.x.10, with 127.0.0.1 (loopback) as backup. Then I replaced the default forwarders, which were deprecated IPv6 placeholder addresses, with the router at 192.168.x.1.
11. **Test DNS.** All three tests passed:

    | Test | Result |
    | --- | --- |
    | A record for `ad.lab.home.arpa` | Resolved to 192.168.x.10 (DC01) |
    | SRV record for `_ldap._tcp.dc._msdcs.ad.lab.home.arpa` | Pointed to `dc01.ad.lab.home.arpa` on port 389 |
    | `google.com` | Returned AAAA and A records through the forwarder |

    ![SRV record lookup for the domain controller](images/p2-04-resolve-srv-record.png)

## How it works under the hood

When someone signs in as `LAB\Administrator`, the client first uses DNS to find a DC (an SRV record lookup), then sends the sign-in request. DC01 checks the credentials against its database and either issues a Kerberos ticket or denies access. The DC also runs DNS for the domain, serves Group Policy from SYSVOL, and replicates its database to any other DCs added later.

![Diagram of domain controller DC01](images/ad-concept-domain-controller.png)

AD is a hierarchical directory. The forest contains the domains, each domain contains OUs, and objects such as users, computers and groups are the leaves. Every object has a distinguished name that reads from the object up to the root, for example `CN=lab.admin,OU=Lab-Users,DC=ad,DC=lab,DC=home,DC=arpa`.

![Diagram of an Active Directory forest](images/ad-concept-forest-microsoft.png)

DC01 hosts the `ad.lab.home.arpa` zone itself, so lookups for anything in my domain stop at DC01. Names outside the domain go to the forwarder, the router. That's also why the router isn't a client DNS server on DC01: it doesn't know the AD zone.

![Diagram of DNS name lookup for the lab domain](images/ad-concept-dns.png)

I chose `home.arpa`, the suffix RFC 8375 reserves for home networks, instead of plain .arpa, which is reserved for internet infrastructure, or .local, which Macs use for Bonjour/mDNS.

## Troubleshooting / lessons learned

- **Parameter typo (Step 3b in the [commands](config-examples.md)).** I typed `-DestinationPefix`, missing the r. The corrected `-DestinationPrefix` ran clean.
- **Registry path (Step 5).** A space after `HKLM:` made PowerShell fail with PathNotFound. Removing the space fixed it.
- **RDP login (Step 6).** "Your credentials did not work" was a rejected password, not a connection problem. The retry worked.
- **RDP certificate warning.** DC01 uses a self-signed certificate, which is normal in a lab. After promotion, the certificate showed the new FQDN.
- **DSRM password (Step 8).** The first promotion failed the prerequisite check because the Safe Mode password was too weak. Nothing changed, and the retry with a stronger password worked. I keep that password in my password manager.
- **Login change.** Before promotion the login was `DC01\Administrator`. A domain controller has no local accounts, so the old local Administrator became the domain Administrator, `LAB\Administrator`.
- **First boot.** The first boot after promotion takes a few minutes while AD and DNS start. Don't reset the VM while it's still applying settings.
- **Silence is success.** Many PowerShell commands print nothing when they work. Tab autocomplete helps avoid typos in command and parameter names.

## Blog post

- [Active Directory Part 1: Windows Server 2022 Domain Controller Build](https://abelkiros.github.io/posts/active-directory-domain-controller-server-2022/)
