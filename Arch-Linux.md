<details><summary><h2><b>Basic Arch Linux Actions</h2></b></summary>

**Install App Updates**

``` bash
sudo pacman -Syu
```
</details>

<details><summary><h2><b>Install the yay AUR Helper</h2></b></summary>

**Install Git CLI**

```bash
sudo pacman -Syu git
```

**Switch to /opt directory**

```bash
cd /opt
```

**Clone the yay GitHub repo**

```bash
sudo git clone https://aur.archlinux.org/yay-git.git && cd yay-git
```

**Install development tools**

```bash
sudo pacman -S --needed base-devel
```

**Build the yay AUR package**

```bash
makepkg -si
```

**Upgrade all packages installed with yay**

```bash
sudo yay -Syu
```
</details>

<details><summary><h2><b>Enable Bluetooth</h2></b></summary>

**Install bluez to manage bluetooth**

``` bash
yay -Syu install bluez bluez-utils
```

**Start the Bluetooth Service**

```bash
sudo systemctl start bluetooth
```

**Setup Bluetooth service to auto-start on reboot**

```bash
systemctl enable bluetooth
```

**Install pipewire if not included with OS install**

```bash
sudo pacman -Syu pipewire-pulse
```
</details>

<details><summary><h2><b>Enable Print Server & Network Printers</h2></b></summary>

**Install CUPS Printing Packages**

```bash
sudo pacman -S cups
```

**Install Printer Config Manager**

```bash
sudo pacman -S system-config-printer
```

**Enable/Start CUPS Daemon**

```bash
sudo systemctl enable cups
sudo systemctl start cups
```
</details>

<details><summary><h2><b>Install/Use Brother Scanner ADS-1200</h2></b></summary>

**Install Required Packages**

```bash
yay -S sane xsane brscan5
```

**Run Xsane to Scan Docs**

```bash
xsane (from terminal)
or find xsane in apps list
```
</details>