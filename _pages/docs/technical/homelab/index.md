---
layout: default
title: "Homelab Overview and Documentation"
permalink: /docs/homelab
---

# Homelab

This page and its children are documentation covering how I set up my own homelab, home network, various servers and machines on that network, and related procedures. This is here mostly for my own reference in case I can't access my local documentation or suffer a catastrophic outage (i.e. my house burns down) and need to rebuild from scratch, but it should also be useful to anyone interested in building their own home lab/network and want to copy my homework.

Overview<br>
├─[OPNsense (firewall/router/gateway)][opnsense]<br>
├─Network switches and APs<br>
│ ├─Mikrotik devices<br>
│ │ ├─CRS310<br>
│ │ ├─CRS112<br>
│ │ └─wAPax<br>
│ └─TP-Link Devices<br>
│&nbsp;&nbsp;&nbsp;&nbsp;└─dumb switch for LAN parties<br>
├─[ProxMox (hypervisor)][proxmox]<br>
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
│ │ ├─qbittorrent/\*arr stack host (seedbox)<br>
│ │ ├─Media server (Jellyfin, ersatzTV)<br>
│ │ └─Home Assistant (home automation hub)<br>
│ │&nbsp;&nbsp;&nbsp;&nbsp;├─Phillips Hue Hub (smart lights)<br>
│ │&nbsp;&nbsp;&nbsp;&nbsp;└─Reolink Cameras<br>
│ │&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;├─Doorbell cam<br>
│ │&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;└─Indoor cams<br>
│ └─Containers<br>
├─LLM server<br>
└─Power stack<br>
&nbsp;&nbsp;├─Smart power strip<br>
&nbsp;&nbsp;├─Automated Transfer Switch<br>
&nbsp;&nbsp;└─Uninterruptible Power Supply<br>
&nbsp;&nbsp;&nbsp;&nbsp;└─Battery Expansion Bay(s)<br>
<br>

[opnsense]: /docs/homelab/network/opnsense
[proxmox]: /docs/homelab/proxmox
