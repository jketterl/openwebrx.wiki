*tbd - setup guide for using hw AMBE dongle *

sample config for NWDR ThumbDV DV3000U, edit Codecserver configuration via 

`sudo nano /etc/codecserver/codecserver.conf`


```
# unix domain socket server for local use
[server:unixdomainsockets]
socket=/tmp/codecserver.sock

# tcp server for use over network
[server:tcp]
port=1073
bind=::

# example config for an USB-3000 or similar device
[device:dv3k]
driver=ambe3k
tty=/dev/ttyUSB1
baudrate=460800
```

systemctl status output of codecserver in sane state:

![image](https://user-images.githubusercontent.com/35285029/218303025-db7888dc-6176-4c4f-abe7-f39a8f714e1a.png)

finding right USB device path

![image](https://user-images.githubusercontent.com/35285029/218303108-efa498b4-6e04-43fa-928a-e7c165140c1d.png)


