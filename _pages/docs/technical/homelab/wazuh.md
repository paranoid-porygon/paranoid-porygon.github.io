---
layout: default
title: "Wazuh home SIEM and XDR"
permalink: /docs/homelab/wazuh
---

* This will become a table of contents (this text will be scrapped).
{:toc}

# Wazuh

[Wazuh](https://wazuh.com/) is an open source Security Information and Event Management (SIEM) and Extended Detection and Response (XDR) platform. It works using a central server to collect and monitor aggregated log data and client-side software called an endpoint agent to generate those logs and events to send to the server.

## 1 Provisioning

I built my Wazuh server from my [Alma VM Template][alma-template], making sure to add a network device.

### 1.1 Install vim

`dnf install vim` as root.

### 1.2 Create non-root user

```
useradd -m <username>
passwd <username>
usermod -aG wheel <username>
```

### 1.3 Enable ssh access

* https://krython.com/post/setting-up-ssh-access-and-security-best-practices-almalinux

As root, run `systemctl enable --now sshd`.

Login from a remote machine using `ssh <username>@<ip-address>`.

#### 1.3.1 Create ssh key on remote device

This assumes you have a hardware auth key installed.

```sh
ssh-keygen -t ed25519-sk -C "you@example.com"
```

```
cat ~/.ssh/id_rsa.pub | ssh USER@HOST "mkdir -p ~/.ssh && cat >> ~/.ssh/authorized_keys"
```

Once the server is configured, the client will either need to manually supply the private key when running the ssh login request, or add it to the ssh-agent and run the ssh agent in the background.

```
cat > ~/.bash_profile << 'EOF'
# SSH Agent Configuration
if [ -z "$SSH_AUTH_SOCK" ]; then
    eval $(ssh-agent -s)
    ssh-add ~/.ssh/id_ed25519
fi
EOF
```

#### 1.3.2 Create new sshd config file requiring ssh key login

As root, create the file `/etc/ssh/sshd_config.d/10-basic-config.conf` and paste the following:

```
# Basic Security Configuration

# Disable root login
PermitRootLogin no

# Enable public key authentication
PubkeyAuthentication yes

# Set authentication methods
AuthenticationMethods publickey

# Disable password authentication after setting up keys
PasswordAuthentication yes
PermitEmptyPasswords no

# Challenge-response authentication
ChallengeResponseAuthentication no

# Kerberos authentication
KerberosAuthentication no
GSSAPIAuthentication no

# Host-based authentication
HostbasedAuthentication no
IgnoreRhosts yes
IgnoreUserKnownHosts yes

# PAM authentication
UsePAM yes

# Disable forwarding
X11Forwarding no
AllowAgentForwarding no
AllowTcpForwarding no
PermitTunnel no

# Disable user environment
PermitUserEnvironment no

# Session settings
MaxAuthTries 3
MaxSessions 10
ClientAliveInterval 300
ClientAliveCountMax 2
LoginGraceTime 60

# Logging
SyslogFacility AUTH
LogLevel INFO
```

## 2 Wazuh Setup

https://documentation.wazuh.com/current/quickstart.html

### 2.1 Installation

As a non-root user, run the following:

```
cd /tmp
curl -sO https://packages.wazuh.com/4.14/wazuh-install.sh && sudo bash ./wazuh-install.sh -a
```
Towards the end, it will spit out login credentials for the web GUI. Save those somewhere.

### 2.2 Allow HTTPS server and reporting port through firewall

https://documentation.wazuh.com/current/getting-started/architecture.html#required-ports

Alma Linux will block the https service according to the default configuration that I use. We need to enable it.

As root, run the following:

```
firewall-cmd --zone=public --add-service=https --permanent
firewall-cmd --zone=public --add-port=514/udp --permanent
firewall-cmd --zone=public --add-port=514/tcp --permanent
firewall-cmd --zone=public --add-port=1514/tcp --permanent
firewall-cmd --zone=public --add-port=1515/tcp --permanent
firewall-cmd --reload
```

And verify that HTTPS is allowed with:

```
firewall-cmd --zone=public --list-all | grep services
```

### 2.3 First-time login

In a web browser, navigate to `<wazuh-ip-address>` and login using the credentials generated during installation.

It will warn you abot an invalid SSL cert. You can fix this later if you have a domain and associated cert.

### 2.4 Configure manager to receive syslogs

In a web browser, navigate to `<wazuh-server-ip>/app/dashboards-settings#/manager/?tab=configuration`.

Verify the existence of the following section, otherwise add it:

```
<remote>
 <connection>syslog</connection>
 <port>514</port>
 <protocol>udp</protocol>
 <allowed-ips><<ip-range-for-devices-sending-logs>>/24</allowed-ips>
 <local_ip><<wazuh-server-ip>></local_ip>
</remote>
```

If you had to add it, either restart the manager in the terminal using `sudo systemctl restart wazuh-manager` or in the Web GUI by clicking `Restart Manager`.

### 2.5 Create custom decoders and rules

#### 2.5.1 Firewall decoder

Navigate to `<wazuh-server-ip>/app/dashboards-settings#/manager/?tab=decoders` and click `Custom decoders`.

Click `Add new decoders file` at the top and paste the following:

```
<decoder name="opnsense-custom">
    <prematch>filterlog</prematch>
</decoder>

<decoder name="opnsense-fields">
    <parent>opnsense-custom</parent>
    <regex>^\s+,\s+,\s+,\s+,\s+,\s+,\s+,\s+,\s+,\s+,\s+,\s+,\s+,\s+,\s+,\s+,\s+</regex>
    <order>logsource,id,action,protocol,srcip,dstip,sreport,dstport</order>
</decoder>
```

Name the file, `Save`, and `Reload`.

#### 2.5.2 Firewall rules

Navigate to `<wazuh-server-ip>/app/dashboards-settings#/manager/?tab=ruleset` and click `Add new rules file`.

Paste the following:

```
<!-- Modify it at your will. -->
<group name="opnsense, custom">
    <rule id="100900" level="0">
        <decoded_as>opnsense-custom</decoded_as>
        <field name="logsource">filterlog</field>
        <description>opnsense firewall rules grouped.</description>
        <group>firewall_allow,pci_dss_1.4,gpg13_4.12</group>
    </rule>
    <rule id="100901" level="4">
        <if_sid>100900</if_sid>
        <action>pass</action>
        <options>no_full_log</options>
        <description>opnsense firewall allow event.</description>
        <group>firewall_allow,pci_dss_1.4</group>
    </rule>
    <rule id="100902" level="5">
        <if_sid>100900</if_sid>
        <action>block</action>
        <options>no_full_log</options>
        <description>opnsense firewall drop event.</description>
        <group>firewall_block,pci_dss_1.4</group>
    </rule>
    <rule id="100903" level="10" frequency="18" timeframe="45">
        <if_matched_sid>100902</if_matched_sid>
        <same_source_ip />
        <description>Multiple opnsense firewall blocks events from same source.</description>
        <mitre>
            <id>T1118</id>
        </mitre>
        <group>multiple_blocks,pci_dss_1.4,pci_dss_10.6.1,gpg13-4.12</group>
    </rule>
</group>
```

## 3 Using Wazuh XDR agents on client machines

### 3.1 Deployment on Linux, Windows, and macOS clients

In the web GUI homepage, click on `Deploy new agent` in the upper left corner of the body of the page.

To install the Wazuh agent on an OPNsense firewall appliance, see the following major section.

### 3.2 Deployment on OPNsense firewall

#### 3.2.1 Install Wazuh agent plugin

* https://mahimsec.medium.com/integration-of-opnsense-firewall-with-wazuh-siem-daa5701b437a

Navigate to `System -> Firmware -> Plugins`.

Search for "os-wazuh-agent" and install. You may need to click `click to show community plugins`.

##### 3.2.1.1 Configure plugin

Navigate to `Services -> Wazuh Agent -> Settings`.

Specify the following:

* General Settings:
	* enable: [X]
	* Manager hostname: <set-during-wazuh-server-setup>
	* Applications: `audit, dhcpd, filter`

#### 3.2.2 Configure syslog forwarding

Navigate to `System -> Settings -> Logging`. Select the `Remote` tab.

In the lower right corner, click the `+` button to add a new destination.

Specify the following:

* Enabled: [X]
* Transport: UDP(4)
* Applications: Select All (or ad hoc)
* Levels: Select All
* Facilities: select relevant
* Hostname: <wazuh-server-ip>
* Port: 514
* rfc5424: [X]
* Suppress duplicate messages: [X]
* Description: Syslog target for Wazuh Manager

Save and then hit Apply.

[alma-template]: /docs/homelab/proxmox/alma-vm-template
