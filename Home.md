# Predefined Images
Currently, the following OSes are offered by grnet:
* [Debian Base](https://github.com/grnet/grnet-images/wiki#debian-base)

## Debian Base
A Debian Wheezy system with only the basic packages installed and the following extra configuration:
### The following extra services are installed:
* The ACPI Daemon:`apt-get install acpid`
* The OpenSSH server:`apt-get install openssh-server`
* The Network Time Protocol daemon:`apt-get install ntp`
* The Network Manager:`apt-get install network-manager --no-install-recommends`

### Support for greek is added:
```
dpkg-reconfigure locales
dpkg-reconfigure console-setfdsup
dpkg-reconfigure keyboard-configuration
```
### PCI Hotplug is enabled (no longer needed)
```sh
echo -e "acpiphp\npci_hotplug" >> /etc/modules
```
### Disable time dependent file system checking and enable count-dependent
```sh
tune2fs -i 0 /dev/vda1
tune2fs -c 25 /dev/vda1
```