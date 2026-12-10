---
layout: default
title: "Homelab/Proxmox"
permalink: /docs/homelab/proxmox
---

* This will become a table of contents (this text will be scrapped).
{:toc}

# Proxmox

This documentation is a perpetual work-in-progress, so if anything is marked as TODO or otherwise missing, Google it.

I initially wrote these notes when Proxmox 8 built on Debian 12 was current. Some parts may no longer apply. Use your big powerful brain to read between the lines. I believe in you <3

## 1 Installation

This guide assumes you already created a working Proxmox install USB drive.

Verify that motherboard battery is charged.

Make sure to put server in UEFI boot mode. Ensure boot order prioritizes install media, followed by SSD's intended for OS.

You may have to manually boot from install media using boot menu. It'll say something like "drive in back port".

### 1.1 Install disk layout

I opted to install Proxmox to a pair of mirrored 256Gb SSDs. These are not plugged into my PCIe RAID controller but indepdently connected via SATA cables.

Run through the install procedure, making sure to select ZFS as the filesystem and to use the two 256Gb drives in a RAID 1 config for install. This will enable redundancy in case one of them failing. Make sure not to install to any of the RAID disks.

Continue with the installation.

## 2 Post-install Procedures

### 2.1 Commonly used post-install script

Assuming installation up to this point has run smoothly, your Proxmox web GUI should be accessible from a web browser at `<whatever-ip-address-it-was-given>:8006` by default. Navigate there and login as `root` with whatever password you created during install.

Run the post install script located here: https://community-scripts.github.io/ProxmoxVE/scripts?id=post-pve-install

### 2.2 Creating a ZFS pool for your VMs

TODO

#### 2.2.1 Creating an encrypted dataset

There isn't really a good reason not to encrypt everythying you can, so let's create an encrypted dataset to live inside your VM pool. Ideally, this will be where you actually store the VM virtual disks. There is no way to do this through the GUI so we'll have to go into the shell.

`<NodeName> -> Shell`

Identify the name of your VM pool and run the following:

```
zfs create vm_pool/crypt -o encryption=on -o keyformat=passphrase
```

Where:
* `vm_pool` is the name of the pool where you plan to store VMs
* `crypt` is the name of the new dataset we're creating right now
* and each `-o` option:
	* `encryption=on` is self-explanatory
	* `keyformat=passphrase` indicates that we want to use a passphrase to unlock the dataset

You will be prompted to create a passphrase.

Run the following to verify encryption:

```
zfs get encryption vm_pool/crypt
```

##### 2.2.1.1 Make dataset visible in Web GUI

Return to the web GUI and navigate to `Dataceter -> Storage` and click `Add -> ZFS`.

Supply the following:

* ID: <name>
* ZFS Pool: vm_pool/crypt 
* Content: Disk image, Container
* Nodes: default
* Enable: [X]
* Thin provision: [X]
* Block size: default (16k)

##### 2.2.1.2 Move existing VMs to new dataset

If you are doing this after having already created some VMs in the VM pool, for each VM disk you want to move, navigate to `<VM name> -> Hardware` and click on the disk that needs to be moved and select `Disk Action -> Move storage`.

Specify the following:
* Disk: [default]
* Target Storage: vm-crypt
* Format: [default]
* Delete source: [X] ; select this so that the old disk on the unencrypted dataset is deleted


##### 2.2.1.3 Decrypting dataset

At Proxmox boot, the dataset will remain encrypted. To run the VMs stored therein, drop into the shell and run the following, providing your passphrase when prompted:

```
zfs load-key vm_pool/crypt
```

## 3 Backup procedures

### 3.1 Installing cryptsetup for encrypted external backups

This section assumes you already have a luks-encrypted external backup drive formatted in a filesystem that Linux can use. I personally use a pair of 1Tb USB-C flash drives (Kabuto and Omanyte) that are luks-encrypted and formatted in ext4.

First, update and upgrade.

```bash
apt-get update
apt-get dist-upgrade
```

Then, install crypt setup

```bash
apt install cryptsetup
```

And finally mount the device:

```bash
cryptsetup luksOpen /dev/sdX <name>
mount /dev/mapper/<name> /mnt/<backups-folder>
```

When done, unmount by:

```bash
umount /mnt/<backups-folder>
cryptsetup luksClose <name>
```

### 3.2 What to back up


#### 3.2.1 Proxmox config files

https://forum.proxmox.com/threads/how-to-backup-proxmox-configuration-files.67789/

Plug in the backup drive and mount it:

```bash
cryptsetup luksOpen /dev/sdX <name>
mount /dev/mapper/<name> /mnt/<backups-folder>
```

Copy:
* `/etc/pve`
* `/etc/network/interfaces`
* `/etc/passwd`
* `/etc/resolv.conf`

When done, unmount by:

```bash
umount /mnt/<backups-folder>
cryptsetup luksClose <name>
```
#### 3.2.2 Virtual disks

TODO how to backup VM disks for quick restore

#### 3.2.3 Relevant guest OS files

You should also backup any relevant files from your guest VMs in addition to or instead of full virtual disk backups. This is useful if you want to rebuild a VM but don't want to clone it; e.g. if you want to transfer your seedbox from Arch to Debian because you realized that running a server on Arch was a fool's errand.


