# Predefined Images
Currently, the following OSes are offered by grnet:
* [Debian Base](https://github.com/grnet/grnet-images/wiki#debian-base)
* [Debian Desktop](https://github.com/grnet/grnet-images/wiki#debian-desktop)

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
