Welcome to the QROrders_backend wiki!

**Setting up Raspberry PI** 
*We followed this tutorial to setting up the raspberry Pi as access point and dhcp server
  https://learn.adafruit.com/setting-up-a-raspberry-pi-as-a-wifi-access-point/install-software

Then we configure the dhcp server and hostapd (access-point), we reboot the raspberry and we got this issue:
http://raspberrypi.stackexchange.com/questions/8614/isc-dhcp-server-install-and-run-problem

We've tried some configurations but we always got that issue.
In addition, in the `/etc/network/interfaces` file, we add the following line:
> gateway 192.168.1.1

The final file is:
> auto lo

> iface lo inet loopback

> iface eth0 inet dhcp

> allow-hotplug wlan0

> iface wlan0 inet static

>   address 192.168.42.1

>   netmask 255.255.255.0

>   gateway 192.168.1.1

> \#iface wlan0 inet manual

> \#wpa-roam /etc/wpa_supplicant/wpa_supplicant.conf

> \#iface default inet dhcp

> up iptables-restore < /etc/iptables.ipv4.nat

And the wlan0 interface has the configured static ip.