---
layout: default
title: "OPNsense router/firewall Documentation"
permalink: /docs/homelab/opnsense
---

# OPNsense

## installation

#### Create Installation media

###### Download and verification

Download the install image, checksums file, sig file for the install image, and the public key pub file.

Make sure you pull up the checksum for your install image and double-check the public key from an official site to compare against the downloaded pub file from the mirror.

See instructions at https://docs.opnsense.org/manual/install.html##download-and-verification. 

```
$ openssl sha256 OPNsense-25.1-vga-amd64.img.bz2
$ openssl base64 -d -in OPNsense-25.1-vga-amd64.img.sig -out /tmp/image.sig
$ bunzip2 OPNsense-25.1-vga-amd64.img.bz2
$ openssl dgst -sha256 -verify OPNsense25.1.pub -signature /tmp/image.sig OPNsense-25.1-vga-amd64.img
$ sudo dd if=OPNsense-25.1-vga-amd64.img of=/dev/sdb bs=16k
```
#### Booting into live disk

After creating install media, plug into motherboard and boot.

###### setup bios

Enable power on by ps2 and usb3.0

move USB drive to first in the boot order.

###### live disk

allow to boot past the config importer.

manually configure interfaces thusly:
* WAN -> igc0
* LAN -> igc3

## Post-install setup

### Interfaces

On both WAN and LAN, toggle `Prevent interface removal`.

### Devices

#### VLAN

Create VLANs for:
* Personal PCs
* Servers
* IOT devices

### Assignments

Assign the igc1 port to POE.

Assign all the VLANs.

### [WAN]

On WAN, `Reject leases from` the AT&T modem IP, which by default is 192.168.1.254

On WAN, enable `Send prefix hint` for DHCPv6

### [LAN]

Leave at default.

### each VLAN

Enable Interface.
Prevent Interface removal.
Static IPv4
No IPv6.
IPv4 address: 192.168.x0.254/24, where x is any digit between 1 and 9 indicating which VLAN is in use.

### [POE]

Go to `Assignments` and assign igc1 at the POE interface.

Once added, make sure the settings for POE mirror LAN with two exceptions:
* don't enable IPv6
* set the static IPv4 address to 192.168.20.254


### System -> Settings -> Tunables

add the following:


| tunable               | value | desc                        |
|-----------------------|-------|-----------------------------|
| dev.igc.0.fc          | 0     | disable flow control on WAN |
| dev.igc.3.fc          | 0     | disable flow control on LAN |
| dev.igc.0.eee_control | 0     | disable EEE on WAN          |
| deb.igc.3.eee_control | 0     | disable EEE on LAN          |

and then reboot machine. These should fix power-related issues with the NIC. May also have to adjust ASPM in the bios as well.

## Firewall

### Aliases

* created alias PrivateNetworks to contain IP ranges for designated private network ranges. This is in preparation for segmenting the VLANS so that they cannot talk to machines on different VLANs.

### Groups

* created private group for LAN and all VLANs

### Rules

#### PersonalPCs

* create rule to block traffic to addresses on private networks
* create rule to allow DNS address on user network

### Shaping

#### Pipes/Queues/Rules

Setup upload and download queues to try to manage bufferbloat.

## Services

### ISC DHCPv4

#### [LAN]

Set range from 1 to 89.
90-99 will be reserved for switches.
100+ is reserved for servers and VMs.
Set PiHole DNS addresses once set up.
Set domain name once acquired.

#### each VLAN

Enable DHCP server.
Specify IP Range.
Save.

#### Leases

Manually specify the following:


| Interface | IP Address     | Hostname        | Desc           |
|-----------|----------------|-----------------|----------------|
| LAN       | 192.168.10.90  | MikroTik-CRS310 | 2.5Gbe switch  |
| LAN       | 192.168.10.91  | MikroTik-CRS112 | POE switch     |
| LAN       | 192.168.10.100 | redacted        | Proxmox Server |
|           |                |                 |                |

## Integreation into Wazuh

See [Wazuh setup guide]()


