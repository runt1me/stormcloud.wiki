1. Download PuTTY from the official website: https://www.chiark.greenend.org.uk/~sgtatham/putty/
2. Follow the instructions to install.
3. Open PuTTY from the start menu (if you will be using it regularly you can also "pin to taskbar")
4. At the PuTTY Configuration default menu, include the following information on the "Session" tab:
  <br>  a. Host Name (or IP address): root@apps.darkage.io
  <br>  b. Port: 22
  <br>  c. Saved Sessions: (your preferred session name)
5. Click "Save" to the right of the Saved Sessions box.
6. Click "Open" at the bottom of the PuTTY Configuration box.

You should now be able to access the Apache Server. Below are a couple useful commands:


Restart apache server: ```systemctl restart apache2```
<br>
Restart node.js server: ```systemctl restart nodejs```
<br>
Show log traceback: ```egrep -A 7 -i traceback /var/log/apache2/error.log```
<br>
Views logs from Node.JS running under systemd: ```journalctl -u nodejs.service | tail -100```