
If the wifi cuts off after some time, run the following :

```sh
sudo iwconfig wlan0 power off
```

Add the line to `/etc/rc.local` to run it at each startup.

```sh
echo 'sudo iwconfig wlan0 power off' >> /etc/rc.local
```
