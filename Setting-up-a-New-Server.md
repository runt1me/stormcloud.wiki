## Setting up a New Server

-- Deploy on Vultr

-- Set up DNS (Namecheap)

-- Configure SSH
---- Login via username and password (root / password from Vultr)
---- Install basic packages
------ apt update / upgrade
------ net-tools
------ vim
------ apache
---- Setup SSH keys
------ add rsa type to ssh config
------ add ssh keys to authorized_keys

------ configure firewall -- iptables // iptables-save // rules.v4 + rules.v6
```
[11:54:11] root@apps:[/root]: cat ufw_sucks
ufw disable
apt-get remove ufw
apt-get purge ufw
apt install iptables iptables-persistent
iptables-save > /etc/iptables/rules.v4
ip6tables-save > /etc/iptables/rules.v6
service iptables restart
service ip6tables restart
```

allow apache 80/443

------ Download barebones apache
-- apache sites
-- apache modules
-- coldfusion stuff 

Installing ColdFusion
Get the .zip file for Linux x86_64 (non-GUI) edition and bring it over to the server
Unzip and run ./cfusion/bin/cfinstall.sh. Make sure to select developer edition at each prompt
```
================================================================================
Install Type
------------

3. Developer Edition

Installation Choice [1]: 3

================================================================================
Select ColdFusion Server Profile
--------------------------------

Development Profile: Use this profile only for development purposes. Note that features like Server Debugging and RDS are enabled by default for this profile.

1. Production Profile + Secure Profile
2. Production Profile
3. Development Profile

Select ColdFusion Server Profile [1]: 3

```
After installing make some edits to `/opt/ColdFusion/cfusion/runtime/conf/server.xml`:
-- Change admin port to 8443
-- Configure HTTPS

Get SSL certificate from R3. Will need barebones apache config for this
```
apt install certbot python3-certbot-apache
certbot --apache -d apps-dev.darkage.io

```