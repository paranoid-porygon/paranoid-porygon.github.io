---
layout: default
title: "OPNsense router/firewall Documentation"
permalink: /docs/homelab/opnsense
---

# OPNsense

This is partial documentation for how I setup my OPNsense router/firewall/gateway. These were mostly taken in shorthand as I worked and need to be revised at some point in the future, but are presented publicly because they are still mostly usable. Some of the config choices are specific to my hardware (BIOS options, interface names and selections, etc.) so revise according to your needs and hardware.

## 1 Installation

### 1.1 Create Installation media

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

After creating install media, plug into motherboard and boot.

### 1.2 Configure BIOS

These settings are specific to my custom firewall but will likely apply to others.

Enable power on by ps2 and usb3.0 because this thing will be headless and needs to be easy to turn on.

Move USB drive to first in the boot order. *Note: you will probably want to change this afterwards so that bad actors can't boot into your firewall. Add an admin password to the BIOS and boot selector if applicable.*

### 1.3 Booting into the live disk

allow to boot past the config importer.

The following applies to my system because I have a fourt-port ethernet card and I didn't want the WAN and LAN ports right next to each other.

manually configure interfaces thusly:
* WAN -> igc0
* LAN -> igc3

## 2 Post-install setup

### 2.1 System -> Settings -> Tunables

add the following:


| tunable               | value | desc                        |
|-----------------------|-------|-----------------------------|
| dev.igc.0.fc          | 0     | disable flow control on WAN |
| dev.igc.3.fc          | 0     | disable flow control on LAN |
| dev.igc.0.eee_control | 0     | disable EEE on WAN          |
| deb.igc.3.eee_control | 0     | disable EEE on LAN          |

and then reboot machine. These should fix power-related issues with the NIC. May also have to adjust ASPM in the bios as well.

If you set up more interfaces in the future using hardware ethernet ports (igc1, igc2), you will need to add the relevant tunables there as well.

### 2.2 Interfaces

In the sidebar, click on the `Interfaces` option. You'll see more options underneath, and we'll run through them in the order they should be set up.

#### 2.2.1 [WAN]

Set the following:

* `Lock`: [X] Prevent interface removal
* `Block private networks`: [X]
* `Block bogon networks`: [X]
* `Reject leases from` the upstream  modem IP, which in my case was 192.168.1.254
* `Send prefix hint` (for DHCPv6) : [X]
* everything else leave default

#### 2.2.2 [LAN]

Set the following:

* `Lock`: [X] Prevent interface removal
* `IPv4 Configuration Type`: Static IPv4
* `IPv6 Configuration Type`: Track Interface (legacy)
* `IPv4 address`: select something that makes sense, like `x.y.z.1` or `x.y.z.254`, making sure that the subnet doesn't conflict with any subnet your upstream modem might be using (if applicable, usually with AT&T modems), and specify the `24` bits
* `Parent interface`: WAN
* `Assign prefix ID`: 0
* everything else leave default

#### 2.2.3 Devices

##### 2.2.3.1 VLAN

Create separate VLANs for things like:

* management VLAN for sysadmin stuff and to prevent lockout
* Personal PCs
* Servers
* IOT devices
* Exposed devices (aka screened subnet or DMZ)
* Game consoles
* Guests
* Blackhole/no internet or ability to see other devices; useful for ports that guest might connect to and to prevent Shadow IT

With the following settings as a basline:

* Device: vlanXX0, where XX are a number between 01 and 25
* Parent: <pick the relevant LAN interface based on which port you want this active on>
* VLAN tag: match the device name above, e.g. `vlan030` would be tag `30`
* LAN priority: I leave this at `Best Effort (0, default)`
* Description: name of this VLAN, e.g. `VLAN30_IOT`

#### 2.2.4 Assignments

Optionally assign the igc1 port to POE. This will be used to plug the POE network switch into an network port on the firewall rather than wasting a port on the other switch.

Assign all the VLANs as follows:

* Enabled: [X]
* Prevent interface removal: [X]
* Device: relevant vlan device
* IPv4 Configuration Type: Static IPv4
* IPv4 Address: 192.168.X0.254/24, where X matches the first digit(s) of the vlan tag
* IPv6 Configuration Type: None

#### 2.2.5 [POE]

Once added, make sure the settings for POE mirror LAN with two exceptions:
* don't enable IPv6
* set the static IPv4 address to 192.168.20.254

## 3 Firewall

### 3.1 Aliases

* created alias PrivateNetworks to contain IP ranges for designated private network ranges. This is in preparation for segmenting the VLANS so that they cannot talk to machines on different VLANs.

### 3.2 Groups

* created private group for LAN and all VLANs

### 3.3 Rules

#### 3.3.1 PersonalPCs

* create rule to block traffic to addresses on private networks
* create rule to allow DNS address on user network

### 3.4 Shaping

#### 3.4.1 Pipes/Queues/Rules

Setup upload and download queues to try to manage bufferbloat.

## 4 Services

### 4.1 ISC DHCPv4

#### 4.1.1 [LAN]

Set range from 1 to 89.
90-99 will be reserved for switches.
100+ is reserved for servers and VMs.
Until PiHole DNS is set up, leave blank; set DNS to 1.1.1.1 and 1.0.0.1 if issues occur.
Set domain name once acquired.

#### 4.1.2 each VLAN

Enable DHCP server.
Specify IP Range.
Save.

#### 4.1.3 Leases

Manually specify static addresses for each server, server VM, IOT device, or other devices that won't be regularly disconnected and reconnecting.

## 5 Integreation into Wazuh

See [Wazuh setup guide](/docs/homelab/wazuh#32-deployment-on-opnsense-firewall)


