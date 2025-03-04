[Source Article](https://ubuntuhandbook.org/index.php/2023/05/adjust-touchpad-scrolling-ubuntu/)

<details open><summary><b>Open terminal and switch to sudo</b></summary>

```bash
sudo su
```
</details>

---

<details open><summary><b>Install lib input tools</b></summary>

```bash
apt install libinput-tools
```
</details>

---

<details open><summary><b>Get current kernel specified touchpad size</b></summary>

> Run below command and then trace the edge of the touchpad completely at least 2-3 loops

```bash
libinput measure touchpad-size 100x100
```

> The output should look like below. Take note of the kernel specified size

```bash
Kernel specified touchpad size: 32.0x19.1mm
User specified touchpad size:   100.0x100.0mm

Kernel axis range:   x [   0..3204], y [   0..1945]
Detected axis range: x [   0..3204], y [   1..1945]
Resolutions calculated based on user-specified size: x 32, y 19 units/mm

Suggested hwdb entry:
Note: the dmi modalias match is a guess based on your machines modalias:
  dmi:bvnInsydeCorp.:bvrV1.11:bd09/30/2022:br1.11:efr1.6:svnAcer:pnSwiftSF314-42:pvrV1.11:rvnRO:rnKona_RN:rvrV1.11:cvnAcer:ct10:cvrV1.11:sku0000000000000000:
Please verify that this is the most sensible match and adjust if necessary.
-8<--------------------------
# Laptop model description (e.g. Lenovo X1 Carbon 5th)
evdev:name:ELAN0504:01 04F3:312B Touchpad:dmi:*svnAcer:*pnSwiftSF314-42**
 EVDEV_ABS_00=::32
 EVDEV_ABS_01=::19
 EVDEV_ABS_35=::32
 EVDEV_ABS_36=::19
-8<--------------------------
Instructions on what to do with this snippet are in /usr/lib/udev/hwdb.d/60-evdev.hwdb
```

</details>

---

<details open><summary><b>Scale virtual touchpad size</b></summary>

> Multiply the 'x' & 'y' values from previous step to change virtual touchpad size

> example, increase size by doing:
>     x: 32 x 1.5 = 48
>     y: 19 x 1.5 = 28.5
> example, decrease size by doing:
>     x: 32 x 0.8 = 25.6
>     y: 19 x 0.8 = 15.2

> Rerun the below command using the new dimensions (round off any decimals)

```bash
libinput measure touchpad-size 26x15
```
</details>

> Save the output lines found between the ``-8<--------------------------`` line breaks

```bash
# Laptop model description (e.g. Lenovo X1 Carbon 5th)
evdev:name:ELAN0504:01 04F3:312B Touchpad:dmi:*svnAcer:*pnSwiftSF314-42**
 EVDEV_ABS_00=::123
 EVDEV_ABS_01=::130
 EVDEV_ABS_35=::123
 EVDEV_ABS_36=::130
```

---

<details open><summary><b>Update Virtual Touchpad size</b></summary>

> Open up a second terminal session
> Create new file and paste contents from previous step

```bash
sudo nano /etc/udev/hwdb.d/61-evdev-local.hwdb
```
</details>

---

<details open><summary><b>Update hardware database</b></summary>

```bash
sudo systemd-hwdb update
```
</details>

---

<details open><summary><b>Reload udev rules</b></summary>

```bash
sudo udevadm trigger /dev/input/event*
```
</details>

---

<details open><summary><b>Restart Computer</b></summary>

> You should see the difference after you reboot your computer. You may also need to adjust the pointer speed after this
</details>