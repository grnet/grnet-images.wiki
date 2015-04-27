# Predefined Images
Currently, the following OSes are offered by grnet:
* [Debian Base](https://github.com/grnet/grnet-images/wiki#debian-base)
* [Debian Desktop](https://github.com/grnet/grnet-images/wiki#debian-desktop)
* [CentOS](https://github.com/grnet/grnet-images/wiki#centos)

## Debian Base
A Debian Wheezy system with only the basic packages installed and the following extra configuration:

* The following extra services are installed:
  * The ACPI Daemon:`apt-get install acpid`
  * The OpenSSH server:`apt-get install openssh-server`
  * The Network Time Protocol daemon:`apt-get install ntp`
  * The Network Manager:`apt-get install network-manager --no-install-recommends`
* Support for greek is added:

  ```
  dpkg-reconfigure locales
  dpkg-reconfigure console-setfdsup
  dpkg-reconfigure keyboard-configuration
  ```
* PCI Hotplug is enabled (no longer needed)

  ```sh
  echo -e "acpiphp\npci_hotplug" >> /etc/modules
  ```
* Time dependent file system checking is disabled

  ```
  tune2fs -i 0 /dev/vda1
  ```
* Count-dependent file system checking is enabled

  ```
  tune2fs -c 25 /dev/vda1
  ```

# Debian Desktop
Debian Desktop is a Debian Wheezy system. The image is created by running a net-install and choosing only to install "Standard system utilities" and "Graphical desktop environment", with the following extra configurations:

* A user with name `User` and username `user` is created
* The following extra packages are installed:
  * The OpenSSH server:`apt-get install openssh-server`
  * The Network Time Protocol daemon:`apt-get install ntp`
* Support for greek is added:

  ```
  dpkg-reconfigure locales
  dpkg-reconfigure console-setfdsup
  dpkg-reconfigure keyboard-configuration
  ```
* Time dependent file system checking is disabled

  ```
  tune2fs -i 0 /dev/vda1
  ```
* Count-dependent file system checking is enabled

  ```
  tune2fs -c 25 /dev/vda1
  ```

## CentOS
CentOS is a really basic (minimal) CentOS 7.0 system which was created using the netinstall CD. The following extra changes were made:

* The following services were installed:
  * The ACPI Daemon: `yum install acpid`
  * The Network Time Protocol daemon: `yum install ntp`
  * The Network Manager: `yum install NetworkManager`

* The ACPI Daemon was enabled to run at boot
  * `HandlePowerKey=ignore` was put in `/etc/systemd/lognind.conf`
  * The following were executed:

    ```
    service acpid start
    chkconfig acpid on
    ```

* The Network Time Protocol deamon was enabled to run at boot

  ```
  yum install ntp
  chkconfig ntpd on
  ```
* Removed the HWADDR line from /etc/sysconfig/network-scripts/ifcfg-eth0
* Time dependent file system checking is disabled

  ```
  tune2fs -i 0 /dev/vda1
  ```
* Count-dependent file system checking is enabled

  ```
  tune2fs -c 25 /dev/vda1
  ```
* Unhidden the GRUB menu
* Changed the resolution to 1024x768
  * Added `GRUB_GFXMODE=1024x768` in `/etc/default/grub`
  * Appended `video=1024x768` in the `GRUB_CMDLINE_LINUX_DEFAULT` variable of `/etc/default/grub`
* Cleaned the yum cache: `yum clean all`