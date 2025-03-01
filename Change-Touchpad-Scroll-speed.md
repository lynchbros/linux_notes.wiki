```bash
sudo su

apt install libinput-tools

libinput measure touchpad-size 100x100

# save measurements for below calculation

# multiply each axis by .07 (to slow down scroll speed)

libinput measure touchpad-size 92x39


# Save below output for use in '/etc/udev/hwdb.d/61-evdev-local.hwdb'

# Laptop model description (e.g. Lenovo X1 Carbon 5th)
evdev:name:ELAN0504:01 04F3:312B Touchpad:dmi:*svnAcer:*pnSwiftSF314-42**
 EVDEV_ABS_00=::35
 EVDEV_ABS_01=::50
 EVDEV_ABS_35=::35
 EVDEV_ABS_36=::50


nano /etc/udev/hwdb.d/61-evdev-local.hwdb

# paste in above output

systemd-hwdb update

udevadm trigger /dev/input/event*
```