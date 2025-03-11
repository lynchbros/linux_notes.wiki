https://github.com/pipewire-debian/pipewire-debian/wiki/Troubleshooting


### Install pulseaudio utilities

```bash
sudo apt install pulseaudio-utils
```

### Restart Bluetooth and reconnect headset to resolve issue temp

```bash
sudo systemctl restart bluetooth
```

### Update BT config

```bash
sudo nano /etc/bluetooth/main.config
```

> Uncomment/Update  (use ctrl + w  to search):

```bash
MultiProfile=multiple
ControllerMode = bredr
...
Disable=Headset  <---- Add this
``` 