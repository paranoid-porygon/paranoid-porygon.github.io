---
layout: default
title: "Homelab Overview and Documentation"
permalink: /docs/homelab
---

# Homelab

This page and its children are documentation covering how I set up my own homelab, home network, various servers and machines on that network, and related procedures. This is here mostly for my own reference in case I can't access my local documentation or suffer a catastrophic outage (i.e. my house burns down) and need to rebuild from scratch, but it should also be useful to anyone interested in building their own home lab/network and want to copy my homework.

Overview<br>
├─OPNsense (firewall/router/gateway)<br>
├─Network switches and APs<br>
│ ├─Mikrotik devices<br>
│ │ ├─CRS310<br>
│ │ ├─CRS112<br>
│ │ └─wAPax<br>
│ └─TP-Link Devices<br>
│   └─dumb switch for LAN parties<br>
├─[ProxMox (hypervisor)](/docs/homelab/proxmox)<br>
│ ├─Virtual machines<br>
│ │ ├─Alma Linux VM template<br>
│ │ │ └─web-facing container (used for web pages, exposed apps, etc)<br>
│ │ ├─Wazuh server (SIEM, XDR)<br>
│ │ ├─TrueNAS (NAS, containerized app host)<br>
│ │ │ ├─SMB (samba) file shares<br>
│ │ │ ├─Syncthing<br>
│ │ │ ├─Linkwarden<br>
│ │ │ ├─Immich<br>
│ │ │ └─Kywix<br>
│ │ ├─Mullvad VPN gateway<br>
│ │ ├─qbittorrent host (seedbox)<br>
│ │ └─Home Assistant (home automation hub)<br>
│ │   ├─Phillips Hue Hub (smart lights)<br>
│ │   └─Reolink Cameras<br>
│ │     ├─Doorbell cam<br>
│ │     └─Indoor cams<br>
│ └─Containers<br>
├─LLM server<br>
└─Power stack<br>
  ├─Automated Transfer Switch<br>
  ├─Uninterruptible Power Supply<br>
  └─Battery Expansion Bay(s)<br>
<br>

## Machines

* Network stack (aka top of rack)
    - [OPNsense][opnsense] (router/firewall)
    - Mikrotik 2.5Gbe managed switch
    - Mikrotik 1Gbe PoE switch
    - Mikrotik wAP
* Proxmox (hypervisor):
    - TrueNAS Scale VM (Storage and related apps/services)
    - seedbox (yar har)
    - web server
* AI server
* Power stack:
    - Automated Transfer Switch
    - UPS and battery expansion bays

### To-implement

* ethernet power controller / smart power strip
* Network Video Recorder
* Hardware NAS

## Services

* Syncthing
* LinkWarden
* Immich
* [TODO] \*arr stack
* [TODO] Jellyfin
* [TODO] ersatzTV
* [TODO] NVR




[opnsense]: /docs/homelab/network/opnsense
