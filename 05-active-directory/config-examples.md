# Active Directory PowerShell commands

[Back to Active Directory](README.md)

> **Sanitized examples.** The domain name and IP addresses below are examples. Replace 192.168.x.10, 192.168.x.1, ad.lab.home.arpa and LAB with your own values.

Run these in PowerShell on the Windows Server 2022 (Server Core) VM, in order. Step 1 (installing the VM) and Step 6 (connecting with mstsc from my Windows PC) have no PowerShell commands on the server.

## Step 2: Check networking

```powershell
Get-NetIPConfiguration
```

## Step 3: Static IP

### 3a: Check the address is free

```powershell
Test-Connection 192.168.x.10 -Count 2
```

### 3b: Clear the old DHCP gateway

```powershell
Remove-NetRoute -InterfaceAlias Ethernet -DestinationPrefix 0.0.0.0/0 -Confirm:$false
```

### 3c: Set the static IP

```powershell
New-NetIPAddress -InterfaceAlias Ethernet -IPAddress 192.168.x.10 -PrefixLength 24 -DefaultGateway 192.168.x.1
```

### 3d: Verify

```powershell
Get-NetIPAddress -InterfaceAlias Ethernet -AddressFamily IPv4 | Select IPAddress, PrefixOrigin
```

## Step 4: Rename to DC01

```powershell
Rename-Computer -NewName DC01 -Restart
```

After the reboot:

```powershell
hostname
```

## Step 5: Enable Remote Desktop

```powershell
Set-ItemProperty -Path 'HKLM:\System\CurrentControlSet\Control\Terminal Server' -Name fDenyTSConnections -Value 0
Enable-NetFirewallRule -DisplayGroup "Remote Desktop"
```

## Step 7: Install the AD DS role

```powershell
Install-WindowsFeature AD-Domain-Services -IncludeManagementTools
```

## Step 8: Promote to domain controller

The first attempt failed because the DSRM password did not meet complexity requirements. I reran the same command with a strong DSRM password, which PowerShell prompts for; no password is stored here.

```powershell
Install-ADDSForest -DomainName "ad.lab.home.arpa" -DomainNetbiosName "LAB" -InstallDns
```

## Step 9: Verify the domain

```powershell
Get-ADDomain | Select DNSRoot, NetBIOSName
```

## Step 10: Point DNS at itself

```powershell
Set-DnsClientServerAddress -InterfaceAlias Ethernet -ServerAddresses 192.168.x.10,127.0.0.1
```

```powershell
Get-DnsServerForwarder
```

Replace the default forwarders with the router. `Set-` replaces the old list; `Add-` would leave the dead entries in front of the router:

```powershell
Set-DnsServerForwarder -IPAddress 192.168.x.1
```

## Step 11: Test DNS

### 11a: Resolve the domain

```powershell
Resolve-DnsName ad.lab.home.arpa
```

### 11b: Find the domain controller (SRV record)

```powershell
Resolve-DnsName _ldap._tcp.dc._msdcs.ad.lab.home.arpa -Type SRV
```

### 11c: Internet names through the forwarder

```powershell
Resolve-DnsName google.com
```
