<details><summary><h2><b>Enable Bluetooth</h2></b></summary>

> Bluetooth services need to be installed before you can connect Bluetooth devices

### Install bluez to manage bluetooth

``` bash
yay -Syu install bluez bluez-utils
```

### Start the Bluetooth Service

```bash
sudo systemctl start bluetooth
```

### Setup Bluetooth service to auto-start on reboot

```bash
systemctl enable bluetooth
```

### Install pipewire if not included with OS install

```bash
sudo pacman -Syu pipewire-pulse
```
</details>