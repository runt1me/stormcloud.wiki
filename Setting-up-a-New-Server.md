# Setting up a New Server

## Deploy on Vultr
Log into Vultr and deploy the new instance. Once it's setup, you should get a username and password which can be used to make the initial SSH connection to its IP address.

## Set up DNS (Namecheap)
Log into namecheap and set up a DNS "A" record for the hostname and IP address. This can be done by going to "Manage" -> "Advanced Settings" -> new record.

## Initial Configuration via SSH
Perform initial login via username and password (root / password from Vultr).

### Install basic packages
```
apt update
apt upgrade
apt install net-tools vim apache2
```
### Setup SSH keys
If necessary, copy over the `authorized_keys` file from another server into `/root/.ssh/authorized_keys`. Then, modify /etc/ssh/sshd_config to allow login with RSA type SSH keys:
```
### /etc/ssh/sshd_config
# Allow ssh-rsa type keys to connect to openssh > 8.8
HostkeyAlgorithms +ssh-rsa
PubkeyAcceptedAlgorithms +ssh-rsa
```
Restart SSH:
`systemctl restart sshd`

## Configure firewall
Copy over `rules.v4` and `rules.v6` from another server to get its firewall config. Then, run the following to uninstall UFW and setup iptables: 
```
ufw disable
apt-get remove ufw
apt-get purge ufw
apt install iptables iptables-persistent
iptables-save > /etc/iptables/rules.v4
ip6tables-save > /etc/iptables/rules.v6
service iptables restart
service ip6tables restart
```
Make sure to allow traffic to apache ports:
```
iptables -I INPUT -p tcp --dport 80 -j ACCEPT
iptables -I INPUT -p tcp --dport 443 -j ACCEPT
iptables -I INPUT -p tcp --dport 8443 -j ACCEPT
```

## Installing ColdFusion
Get the .zip file for Linux x86_64 (non-GUI) edition and bring it over to the server. Unzip and run ./cfusion/bin/cfinstall.sh. Make sure to select developer edition at each prompt.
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

## Configure SSL certificates
Get SSL certificate from R3. Will need barebones apache config for this
```
apt install certbot python3-certbot-apache
certbot --apache -d apps-dev.darkage.io
certbot renew --dry-run
```
Allegedly certbot now sets up automatic renewal for the certificate via a systemd timer.

```
systemctl status certbot.timer
● certbot.timer - Run certbot twice daily
     Loaded: loaded (/lib/systemd/system/certbot.timer; enabled; vendor preset: enabled)
     Active: active (waiting) since Tue 2024-09-17 12:34:47 UTC; 7min ago
    Trigger: Wed 2024-09-18 10:45:58 UTC; 22h left
   Triggers: ● certbot.service

Sep 17 12:34:47 apps-dev systemd[1]: Started Run certbot twice daily.
```

## Configure SSL certificates - ColdFusion
Once you have the cert from R3 you will need to setup the cert with the ColdFusion keystore. The keystore basically loads the key into memory and just keeps it there, so it won't load in the updated cert/key files once they renew (gross lol)
```
openssl pkcs12 -export -in /etc/letsencrypt/live/apps-dev.darkage.io/cert.pem -inkey /etc/letsencrypt/live/apps-dev.darkage.io/privkey.pem -out cf.p12 -name cert_pkcs12 -CAfile /etc/letsencrypt/live/apps-dev.darkage.io/fullchain.pem -caname root
Enter Export Password:
Verifying - Enter Export Password:

/opt/ColdFusion/jre/bin/keytool -importkeystore -srckeystore /opt/ColdFusion/cfusion/runtime/conf/cf.p12 -destkeystore /opt/ColdFusion/jre/bin/cf.keystore
```
Follow the prompts with the passwords. And then add the relevant password to the server.xml file. Make sure that the alias name that you specify on the keytool command matches what you put in server.xml.

After installing make some edits to `/opt/ColdFusion/cfusion/runtime/conf/server.xml` to change the admin port to 8443 and configure HTTPS.
```
### /opt/ColdFusion/cfusion/runtime/conf/server.xml
  <Connector
    port="8443" protocol="HTTP/1.1"
    connectionTimeout="20000" secure="true" maxThreads="150"
    keystoreFile="<PATH TO FILE>"
    keystorePass="<PASSWORD>"
    keyAlias="<ALIAS>"
    SSLEnabled="true" scheme="https"
    clientAuth="false" sslProtocol="TLS"
  />
```
Restart ColdFusion server:
`/opt/ColdFusion/cfusion/bin/coldfusion restart`

Once this is done you should hopefully be able to login to the ColdFusion administrator panel: `https://<server name>:8443/CFIDE/administrator`

## Apache -> ColdFusion connector
```
apt install libapache2-mod-jk

# Add the following lines to /etc/apache2/apache2.conf:
Include "/etc/apache2/mod_jk.conf"
Include "/opt/ColdFusion/config/wsconfig/1/mod_jk_vhost.conf"

# Make sure that mod_jk is only loaded once. If it is listed in /etc/apache2/apache2.conf, it should not be loaded by apache's module system.
a2dismod jk

# Connector script for ColdFusion and Apache
/opt/ColdFusion/cfusion/runtime/bin/wsconfig -ws Apache -dir /etc/apache2 -bin /usr/sbin/apache2 -script /usr/sbin/apachectl -v

### Modify /etc/apache2/workers.properties:
# Change "localhost" to "127.0.0.1" for the worker.cfusion.host value
# Having "localhost" here has caused failures in the past to resolve the name for IPv6 requests
worker.cfusion.host=127.0.0.1
```
## Configure SSL certificates - Base Apache

Configuring Apache with SSL is done by adding the path to the certificate to one of the enabled sites files. For example:
```
# /etc/apache2/sites-available/000-default-le-ssl.conf
<IfModule mod_ssl.c>
<VirtualHost *:443>

    SSLCertificateFile /etc/letsencrypt/live/apps-dev.darkage.io/fullchain.pem
    SSLCertificateKeyFile /etc/letsencrypt/live/apps-dev.darkage.io/privkey.pem

</VirtualHost>
</IfModule>
```

Editing the virtual hosts files is very site-specific and out of scope for this guide. You can probably use another one as a template, but you will need to change some settings. At the very least you will need to change the ServerName directives.

Once that is complete, enable the sites that you want to use:
`a2ensite <site name>`

You might need to install / enable some modules as you go:
```
# Install WSGI
apt install libapache2-mod-wsgi-py3

# Enable proxying
a2enmod proxy
```

Install the MySQL connector and setup ColdFusion MySQL data source. Extract the `.jar` file from the connector and save it to `/opt/ColdFusion/cfusion/lib`. To setup the data source, you will need to go into the ColdFusion admin panel and enter the server name, database name, username, password, and so on.

