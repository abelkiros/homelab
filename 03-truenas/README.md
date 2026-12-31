# 03: TrueNAS SCALE storage on Proxmox

[Back to overview](../README.md)

## Key concepts

- **NAS.** Network-attached storage is a central place for files that other devices open over the network.
- **Disk passthrough.** Proxmox hands a whole physical disk to a VM, and the VM controls it. Here, the VM is TrueNAS.
- **Disk identity.** `-scsi1 /dev/disk/by-id/...` tells Proxmox which physical disk to attach. The `,serial=...` option sets the identifier the guest sees. These are separate settings.
- **ZFS pool.** ZFS is a filesystem that stores data across one or more disks and keeps checksums, so it can detect corrupted data.
- **Dataset.** A filesystem inside a pool with its own settings and permissions, like a folder you can give its own rules.
- **SMB.** The file-sharing protocol Windows uses. On Windows, a share opens with a path like `\\10.0.30.12\backups`.

A small example: with one disk in a **stripe**, every file has one copy. If that disk fails, the files are gone. With two disks in a **mirror**, both hold the same data, so one can fail and the other still has everything. My test pool is a single-disk stripe.

| Layout | Disk failures tolerated |
| --- | --- |
| Single-disk stripe (what I use) | None |
| Two-disk mirror | One |
| RAIDZ1 | One per group of disks |
| RAIDZ2 | Two per group of disks |

## Why I did it

I wanted a central place for files and backups in the lab, and a way to practice recovering data, including after a disk failure. I ran TrueNAS SCALE as a VM with a 1 TB external USB drive. A dedicated NAS wasn't in the budget. It's a single drive, so nothing important lives only there.

## Setup steps

The commands below are sanitized examples. Replace the placeholders with your own values.

1. **Create the VM and install TrueNAS SCALE.** I gave it 2 vCPUs, 8 GB of RAM and a 32 GB boot disk, and set up access to its web interface. After installation I removed the virtual CD/DVD drive, since the installer wasn't needed anymore.
2. **Find the data drive on the Proxmox host.** I listed the disks and their stable names so I wouldn't attach the wrong one:

   ```console
   lsblk -o NAME,SIZE,MODEL,TRAN
   ls -l /dev/disk/by-id/ | grep 'sda$'
   ```

   Names under `/dev/disk/by-id/` stay the same after a reboot. Short names like `sda` can change depending on what's connected.

3. **Shut the VM down completely.** Hardware changes on a running VM are only queued as pending. I used a full shutdown, not a reboot.
4. **Read the current VM config first.** I copied the existing boot disk settings exactly from `qm config`, because one wrong character there can stop the VM from booting.
5. **Check the data disk attachment and give both disks distinct identifiers.** I had already attached the data disk in my first attempt. This time I set identifiers on both disks:

   ```console
   # Example: boot disk, keeping its existing settings and adding an identifier
   qm set <VM_ID> -scsi0 local:<VM_ID>/vm-<VM_ID>-disk-0.qcow2,iothread=1,size=32G,ssd=1,serial=EXAMPLEBOOT

   # Example: data disk, passed through whole
   qm set <VM_ID> -scsi1 /dev/disk/by-id/<DATA_DISK_ID>,serial=EXAMPLEDATA
   ```

   TrueNAS needs both disks to report different identifiers. Initially neither had one.

6. **Verify and start the VM.** I checked `qm config <VM_ID>` again and then started TrueNAS.
7. **Create the pool.** Under **Storage › Create Pool**, I chose the 1 TB data disk with a Stripe layout. The 32 GB boot disk stays separate and isn't a copy of the data.
8. **Create a dataset and share it.** Under **Datasets**, I added `backups` with the **SMB** preset and checked **Create SMB Share**. The preset has to be chosen at creation, because some of its settings, like ignoring upper and lower case in filenames, can't be changed later.
9. **Start SMB automatically.** Under **System › Services**, I started SMB and set it to start automatically, so the share comes back after a reboot.
10. **Create a dedicated account for the share.** Connecting with the admin account would give a lot of access just to open a folder. Instead, this account can only use SMB:

    | Setting | Example value |
    | --- | --- |
    | Account | `<share-user>` |
    | SMB access | Enabled |
    | TrueNAS web admin access | Disabled |
    | Shell access | Disabled |
    | SSH access | Disabled |
    | Sign-in | Generated credential stored in my password manager |

11. **Test from Windows.** I opened the share with Win+R and `\\10.0.30.12\backups` (example address) and signed in as `10.0.30.12\<share-user>`. Putting the server address in front tells Windows to use the TrueNAS account, not an account on the local PC.

TrueNAS keeps the same address through a DHCP reservation on the UniFi gateway.

## How it works under the hood

The path for saving a file is:

1. Windows opens the SMB share on port 445.
2. Because my PC is on Main and TrueNAS is on Homelab, the UniFi gateway checks its firewall rules and allows the connection.
3. TrueNAS checks which account signed in and what that account is allowed to do.
4. ZFS writes the data to the dataset and stores a checksum with it.
5. Proxmox passes those disk writes from the virtual disk to the physical USB drive.

TrueNAS tracks disks by the identifiers the virtual disks report. Changing the name Proxmox uses to find a disk on the host doesn't set the identifier TrueNAS sees, which is why it didn't fix my first error.

Later, I ran a ZFS **scrub**. A scrub reads the data in the pool and compares it with the stored checksums. That's how I checked that a disk conflict hadn't damaged anything.

## Troubleshooting / lessons learned

- **TrueNAS refused to create the pool.** The error was:

  ```console
  Disks have duplicate serial numbers: None (sda, sdb).
  ```

  Proxmox doesn't give virtual disks an identifier unless you set one, so both disks reported "None". I first switched between the drive's `ata-` and `usb-` names, which changed how Proxmox found the disk but not what TrueNAS saw. Setting a different `serial=` value on both disks fixed it, and the pool was created on the first try after that.

- **"The specified network password is not correct."** I had filled out the user form but never clicked Save, so the account didn't exist. Getting to a login prompt at all told me the network connection worked and the problem was signing in.
- **The share account couldn't log in through a browser.** That's correct behavior. The browser opens the TrueNAS admin page, and the share account is deliberately blocked from it. The rejection confirmed the restriction worked.
- **The same disk was mounted on the host.** Covered in [02-proxmox](../02-proxmox/README.md#troubleshooting--lessons-learned). The pool stayed online and the scrub found 0 errors.
- **USB and ZFS are fine for this lab.** A USB disconnect can take the pool offline. A sturdier setup would pass a whole SATA controller through to the VM.

Still to do: periodic snapshots, a second disk for a mirror or an offsite copy, NFS sharing, and a restore test. I'll only consider backups done once I've restored a file and checked its contents.

## Blog posts

- [Part 1: Running TrueNAS on Proxmox](https://abelkiros.github.io/posts/truenas-on-proxmox/)
- [Part 2: Fixing the disk error and sharing my first dataset](https://abelkiros.github.io/posts/truenas-on-proxmox-fixed/)
