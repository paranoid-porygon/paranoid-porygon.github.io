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
│ &nbsp;&nbsp;&nbsp;├─Mikrotik devices<br>
│ &nbsp;&nbsp;&nbsp;│ &nbsp;&nbsp;&nbsp;├─CRS310<br>
│ &nbsp;&nbsp;&nbsp;│ &nbsp;&nbsp;&nbsp;├─CRS112<br>
│ &nbsp;&nbsp;&nbsp;│ &nbsp;&nbsp;&nbsp;└─wAPax<br>
│ &nbsp;&nbsp;&nbsp;└─TP-Link Devices<br>
│&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;└─dumb switch for LAN parties<br>
├─[ProxMox (hypervisor)][proxmox]<br>
│ &nbsp;&nbsp;&nbsp;├─Virtual machines<br>
│ &nbsp;&nbsp;&nbsp;│ &nbsp;&nbsp;&nbsp;├─Alma Linux VM template<br>
│ &nbsp;&nbsp;&nbsp;│ &nbsp;&nbsp;&nbsp;│ &nbsp;&nbsp;&nbsp;└─web-facing template (used for web pages, exposed apps, etc)<br>
│ &nbsp;&nbsp;&nbsp;│ &nbsp;&nbsp;&nbsp;├─Wazuh server (SIEM, XDR)<br>
│ &nbsp;&nbsp;&nbsp;│ &nbsp;&nbsp;&nbsp;├─TrueNAS (NAS, containerized app host)<br>
│ &nbsp;&nbsp;&nbsp;│ &nbsp;&nbsp;&nbsp;│ &nbsp;&nbsp;&nbsp;├─SMB (samba) file shares<br>
│ &nbsp;&nbsp;&nbsp;│ &nbsp;&nbsp;&nbsp;│ &nbsp;&nbsp;&nbsp;├─Syncthing<br>
│ &nbsp;&nbsp;&nbsp;│ &nbsp;&nbsp;&nbsp;│ &nbsp;&nbsp;&nbsp;├─Linkwarden<br>
│ &nbsp;&nbsp;&nbsp;│ &nbsp;&nbsp;&nbsp;│ &nbsp;&nbsp;&nbsp;├─Immich<br>
│ &nbsp;&nbsp;&nbsp;│ &nbsp;&nbsp;&nbsp;│ &nbsp;&nbsp;&nbsp;└─Kywix<br>
│ &nbsp;&nbsp;&nbsp;│ &nbsp;&nbsp;&nbsp;├─Mullvad VPN gateway<br>
│ &nbsp;&nbsp;&nbsp;│ &nbsp;&nbsp;&nbsp;├─qbittorrent/\*arr stack host (seedbox)<br>
│ &nbsp;&nbsp;&nbsp;│ &nbsp;&nbsp;&nbsp;├─Media server (Jellyfin, ersatzTV)<br>
│ &nbsp;&nbsp;&nbsp;│ &nbsp;&nbsp;&nbsp;└─Home Assistant (home automation hub)<br>
│ &nbsp;&nbsp;&nbsp;│&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;├─Phillips Hue Hub (smart lights)<br>
│ &nbsp;&nbsp;&nbsp;│&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;└─Reolink Cameras<br>
│ &nbsp;&nbsp;&nbsp;│&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;├─Doorbell cam<br>
│ &nbsp;&nbsp;&nbsp;│&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;└─Indoor cams<br>
│ &nbsp;&nbsp;&nbsp;└─Containers<br>
├─LLM server<br>
└─Power stack<br>
&nbsp;&nbsp;&nbsp;├─Smart power strip<br>
&nbsp;&nbsp;&nbsp;├─Automated Transfer Switch<br>
&nbsp;&nbsp;&nbsp;└─Uninterruptible Power Supply<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;└─Battery Expansion Bay(s)<br>
<br>

[opnsense]: /docs/homelab/network/opnsense
[proxmox]: /docs/homelab/proxmox
