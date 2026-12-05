# Windows

## WinPodX

```sh
sudo apt install freerdp-x11 libfreerdp-client3-3  python3-tomli python3-pyside6.qtwidgets python3-pyside6.qtsvg
version=$(curl -Ls https://api.github.com/repos/kernalix7/winpodx/releases/latest | jq ".tag_name" --raw-output | cut -c2-)
wget -q "https://github.com/kernalix7/winpodx/releases/download/v${version}/winpodx_${version}_all_ubuntu2604.deb" -O /tmp/winpodx-${version}.deb \
&& sudo dpkg --install /tmp/winpodx-${version}.deb
```

## WinApps

Installation:
1. Configure a Windows VM using Docker: https://github.com/winapps-org/winapps/blob/main/docs/docker.md
1. Install Dependencies:
    `sudo apt install -y curl dialog freerdp3-x11 git iproute2 libnotify-bin netcat-openbsd`
1. Create a WinApps Configuration File
1. Test FreeRDP:
    `xfreerdp3 /u:"Wout" /p:"wout" /v:127.0.0.1 /cert:tofu`
1. Run the WinApps Installer
    `bash <(curl https://raw.githubusercontent.com/winapps-org/winapps/main/setup.sh)`

To start/stop/etc the Docker container:
```sh
docker compose --file ~/.config/winapps/compose.yaml start
```

To install applications:
```sh
winapps-setup
```


## VirtualBox

To extract the license key from hardware:
```
sudo strings /sys/firmware/acpi/tables/MSDM
```

### See also

* https://leduccc.medium.com/prevent-activation-issues-on-your-qemu-windows-guest-with-oem-windows-licenses-5bf03ecf513d
* https://forums.virtualbox.org/viewtopic.php?t=107226
* https://www.virtualbox.org/manual/UserManual.html#changeacpicust
