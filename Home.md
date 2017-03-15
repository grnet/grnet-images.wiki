# Predefined Images

Currently, the following OSes are offered by grnet:
* [Debian Base](https://github.com/grnet/grnet-images/wiki#debian-base)
* [Debian Desktop](https://github.com/grnet/grnet-images/wiki#debian-desktop)
* [CentOS](https://github.com/grnet/grnet-images/wiki#centos)
* [Fedora Desktop](https://github.com/grnet/grnet-images/wiki#fedora-desktop)
* [Ubuntu Desktop](https://github.com/grnet/grnet-images/wiki#ubuntu-desktop)
* [Ubuntu Desktop (old)](https://github.com/grnet/grnet-images/wiki#ubuntu-desktop-old)
* [Ubuntu Server](https://github.com/grnet/grnet-images/wiki#ubuntu-server)
* [Kubuntu](https://github.com/grnet/grnet-images/wiki#kubuntu)
* [OpenSUSE Desktop](https://github.com/grnet/grnet-images/wiki#opensuse-desktop)
* [OpenSUSE Server](https://github.com/grnet/grnet-images/wiki#opensuse-server)
* [Oracle Linux](https://github.com/grnet/grnet-images/wiki#oracle-linux)
* [Windows 2008 R2](https://github.com/grnet/grnet-images/wiki#windows-2008-r2)
* [Windows 2012/2012 R2](https://github.com/grnet/grnet-images/wiki#windows-20122012-r2)
* [FreeBSD](https://github.com/grnet/grnet-images/wiki#freebsd)
* [CoreOS](https://github.com/grnet/grnet-images/wiki#coreos)

## Debian Base

A Debian Jessie system with only the basic packages installed and the following
extra configuration, before running snf-image-creator:

* The following extra services are installed:
  * The ACPI Daemon: `apt-get install acpid`
  * The OpenSSH server: `apt-get install openssh-server`
  * The Network Time Protocol daemon: `apt-get install ntp`
  * The Network Manager: `apt-get install network-manager --no-install-recommends`
* Put `managed=true` in `/etc/NetworkManager/NetworkManager.conf` to allow the
  Network Manager to manage all the interfaces.
* Used `http://httpredir.debian.org/debian` Debian mirror in
  `/etc/apt/sources.list`.
* Added support for Greek:
  ```
  dpkg-reconfigure locales
  dpkg-reconfigure console-setfdsup
  dpkg-reconfigure keyboard-configuration
  ```
* PCI Hotplug is enabled (no longer needed):
  ```sh
  echo -e "acpiphp\npci_hotplug" >> /etc/modules
  ```
* Time-dependent file system checking was disabled: `tune2fs -i 0 /dev/vda1`.
* Count-dependent file system checking was enabled: `tune2fs -c 25 /dev/vda1`.
* Did a full upgrade: `apt-get update && apt-get dist-upgrade`.
* Cleared the local apt reporistory: `apt-get clean`.

# Debian Desktop

Debian Desktop is a Debian Wheezy system. The image is created by using a
netinst CD and choosing only to install "Standard system utilities" and
"Graphical desktop environment", with the following extra configurations before
running snf-image-creator:

* A user with name `User` and username `user` is created.
* The following extra packages are installed:
  * The OpenSSH server: `apt-get install openssh-server`
  * The Network Time Protocol daemon: `apt-get install ntp`
  * X2Go server: `apt-get install x2goserver`
* Put `managed=true` in `/etc/NetworkManager/NetworkManager.conf` to allow the
  Network Manager to manage all the interfaces.
* Used `ftp.cc.uoc.gr` Debian mirror in `/etc/apt/sources.list` that supports
  IPv6.
* Support for Greek was added:
  ```
  dpkg-reconfigure locales
  dpkg-reconfigure console-setfdsup
  dpkg-reconfigure keyboard-configuration
  ```
* Time dependent file system checking was disabled: `tune2fs -i 0 /dev/vda1`.
* Count-dependent file system checking was enabled: `tune2fs -c 25 /dev/vda1`.
* Did a full upgrade: `apt-get update && apt-get dist-upgrade`.
* Cleared the local apt reporistory: `apt-get clean`.

## CentOS

CentOS is a really basic (minimal) CentOS 7.0 system which was created using the
netinst CD. The following extra changes were made before running
snf-image-creator:

* The following services were installed:
  * The ACPI Daemon: `yum install acpid`
  * The Network Time Protocol daemon: `yum install ntp`
  * The Network Manager: `yum install NetworkManager`
* The ACPI Daemon was enabled to run at boot:
  * `HandlePowerKey=ignore` was put in `/etc/systemd/lognind.conf`
  * The following were executed:
    ```
    service acpid start
    chkconfig acpid on
    ```
* The Network Time Protocol deamon was enabled to run at boot:
  ```
  service ntpd start
  chkconfig ntpd on
  ```
* Removed the HWADDR line from `/etc/sysconfig/network-scripts/ifcfg-eth0`.
* Time dependent file system checking was disabled: `tune2fs -i 0 /dev/vda1`.
* Count-dependent file system checking was enabled: `tune2fs -c 25 /dev/vda1`.
* Unhiddened the GRUB menu.
* Changed the resolution to 1024x768:
  * Added `GRUB_GFXMODE=1024x768` in `/etc/default/grub`
  * Appended `video=1024x768` in the `GRUB_CMDLINE_LINUX_DEFAULT` variable of
    `/etc/default/grub`.
* Did a full update: `yum upgrade`.
* Cleaned the yum cache: `yum clean all`.

## Fedora Desktop

The image is based on the Fedora 23 MATE Compiz spin. The following extra
configurations where made before running snf-image-creator:

* A separate `/boot` partition was added during the installation process.
* A unprivileged user with username `user` was added during the installation process.
* Installed the following services:
  * X2Go server: `yum install x2goserver`
* The ACPI Daemon was enabled to run at boot:
  * `HandlePowerKey=ignore` was put in `/etc/systemd/logind.conf`
  * `yum install acpid`
  * `systemctl enable acpid`
* Enabled ssh at startup: `systemctl enable sshd.service`.
* Disabled time-dependent file system checking:
  ```
  tune2fs -i 0 /dev/vda1
  tune2fs -i 0 /dev/vda2
  ```
* Enabled count-dependent file system checking:
  ```
  tune2fs -c 25 /dev/vda1
  tune2fs -c 25 /dev/vda2
  ```
* Changed resolution to 1024x768:
  * Added `GRUB_GFXMODE=1024x768` in `/etc/default/grub` (not needed any more).
  * Appended `video=1024x768` in the `GRUB_CMDLINE_LINUX_DEFAULT` variable of
    `/etc/default/grub`.
  * Created the file `/etc/X11/xorg.conf.d/40-monitor.conf` with the following
    content:
    ```
    Section "Monitor"
      Identifier "VGA-0"
      Option "PreferredMode" "1024x768"
    EndSection
    ```
* Did a full update: `dnf upgrade`.
* Cleared the yum cache: `dnf clean all`.

## Ubuntu Desktop

Ubuntu Desktop is a default Ubuntu MATE 16.04 LTS system. The following extra
configuration tasks where performed before running snf-image-creator:

* A user with username `user` and name `User` was added.
* Predictable Network Interface Names were disabled by appending `net.ifnames=0
  biosdevname=0` to `GRUB_CMDLINE_LINUX` in `/etc/default/grub` and re-running:
  `sudo update-grub`.
* Grub menu was unhiddened by commenting out `GRUB_HIDDEN_TIMEOUT` and
  `GRUB_HIDDEN_TIMEOUT_QUIET` in `/etc/default/grub` and re-running: `sudo
  update-grub`.
* Changed resolution to 1024x768:
  * Added `GRUB_GFXMODE=1024x768` in `/etc/default/grub`.
  * Appended `video=1024x768` in the `GRUB_CMDLINE_LINUX_DEFAULT` variable of
    `/etc/default/grub`.
  * Created the file `/etc/X11/xorg.conf.d/40-monitor.conf` with the following
    content:
    ```
    Section "Monitor"
      Identifier "VGA-0"
      Option "PreferredMode" "1024x768"
    EndSection
    ```
* The following extra packages are installed:
  * The ACPI Daemon:`sudo apt-get install acpid`
  * The OpenSSH server:`sudo apt-get install openssh-server`
  * The Network Time Protocol daemon:`sudo apt-get install ntp`
* Put `managed=true` in `/etc/NetworkManager/NetworkManager.conf` to allow the
  Network Manager to manage all the interfaces.
* Used `ftp.cc.uoc.gr` Debian mirror in `/etc/apt/sources.list` that supports
  IPv6.
* Put `HandlePowerKey=ignore` in `/etc/systemd/logind.conf` to let the Power Key
  be handled by acpid.
* Installed x2goserver:
  ```
  sudo add-apt-repository ppa:x2go/stable
  sudo apt-get update
  sudo apt-get install x2goserver*
  ```
* Added Greek locale by executing: `sudo locale-gen el_GR.UTF-8`.
* Disabled time-dependent file system checking: `tune2fs -i 0 /dev/vda1`.
* Enabled count-dependent file system checking: `tune2fs -c 25 /dev/vda1`.
* Disabled guest session in lighdm: `sudo sh -c 'printf
  "[SeatDefaults]\nallow-guest=false\n" >
  /usr/share/lightdm/lightdm.conf.d/50-no-guest.conf'`.
* Performed a full upgrade: `sudo apt-get update && sudo apt-get dist-upgrade`.
* Cleared the local apt reporistory: `sudo apt-get clean`.

## Ubuntu Desktop (old)

Ubuntu Desktop is a default Ubuntu 14.04 LTS system. The following extra
configuration tasks where performed before running snf-image-creator:

* A user with username `user` and name `User` was added.
* Grub menu was unhidden by commenting out `GRUB_HIDDEN_TIMEOUT` and
  `GRUB_HIDDEN_TIMEOUT_QUIET` in `/etc/default/grub` and re-running:
  `sudo update-grub`.
* Changed resolution to 1024x768:
  * Added `GRUB_GFXMODE=1024x768` in `/etc/default/grub`.
  * Appended `video=1024x768` in the `GRUB_CMDLINE_LINUX_DEFAULT` variable of
    `/etc/default/grub`.
  * Created the file `/etc/X11/xorg.conf.d/40-monitor.conf` with the following
    content:
    ```
    Section "Monitor"
      Identifier "VGA-0"
      Option "PreferredMode" "1024x768"
    EndSection
    ```
* The following extra packages are installed:
  * The ACPI Daemon:`sudo apt-get install acpid`
  * The OpenSSH server:`sudo apt-get install openssh-server`
  * The Network Time Protocol daemon:`sudo apt-get install ntp`
* Put `managed=true` in `/etc/NetworkManager/NetworkManager.conf` to allow the
  Network Manager to manage all the interfaces.
* Used `ftp.cc.uoc.gr` Debian mirror in `/etc/apt/sources.list` that supports
  IPv6.
* Put `HandlePowerKey=ignore` in `/etc/systemd/logind.conf` to let the Power Key
  be handled by acpid.
* Installed x2goserver:
  ```
  sudo add-apt-repository ppa:x2go/stable
  sudo apt-get update
  sudo apt-get install x2goserver*
  ```
* Added Greek locale by executing: `sudo locale-gen el_GR.UTF-8`.
* Disabled time-dependent file system checking: `tune2fs -i 0 /dev/vda1`.
* Enabled count-dependent file system checking: `tune2fs -c 25 /dev/vda1`.
* Disabled guest session in lighdm: `sudo sh -c 'printf
  "[SeatDefaults]\nallow-guest=false\n" >
  /usr/share/lightdm/lightdm.conf.d/50-no-guest.conf'`.
* Installed MATE and made it the default session by running:
  ```
  echo "deb http://repo.mate-desktop.org/archive/1.8/ubuntu $(lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/mate-desktop.list
  wget -qO - http://mirror1.mate-desktop.org/debian/mate-archive-keyring.gpg | sudo apt-key add -
  sudo apt-get update
  sudo apt-get install mate-core mate-desktop-environment mate-notification-daemon
  sudo mv /usr/share/lightdm/lightdm.conf.d/50-ubuntu.conf /usr/share/lightdm/lightdm.conf.d/50-mate.conf
  sudo sed -i 's/ubuntu/mate/g' /usr/share/lighdm/lightdm.conf.d/50-mate.conf
  ```
* Performed a full upgrade: `sudo apt-get update && sudo apt-get dist-upgrade`.
* Cleared the local apt reporistory: `sudo apt-get clean`.

## Ubuntu Server

Ubuntu Desktop is a default Ubuntu Server16.04 LTS system. The following extra
configuration tasks where performed before running snf-image-creator:

* A user with username `user` and name `User` was added.
* Predictable Network Interface Names were disabled by appending `net.ifnames=0
  biosdevname=0` to `GRUB_CMDLINE_LINUX` in `/etc/default/grub` and re-running:
  `sudo update-grub`.
* Grub menu was unhidden by commenting out `GRUB_HIDDEN_TIMEOUT` and
  `GRUB_HIDDEN_TIMEOUT_QUIET` in `/etc/default/grub` and re-running:
  `sudo update-grub`.
* Changed resolution to 1024x768:
  * Added `GRUB_GFXMODE=1024x768` in `/etc/default/grub`.
  * Appended `video=1024x768` in the `GRUB_CMDLINE_LINUX_DEFAULT` variable of
    `/etc/default/grub`.
* The following extra packages are installed:
  * The ACPI Daemon:`sudo apt-get install acpid`
  * The OpenSSH server:`sudo apt-get install openssh-server`
  * The Network Time Protocol daemon:`sudo apt-get install ntp`
  * The Network Manager: `sudo apt-get install network-manager --no-install-recommends`
* Put `managed=true` in `/etc/NetworkManager/NetworkManager.conf` to allow the
  Network Manager to manage all the interfaces.
* Used `ftp.cc.uoc.gr` Debian mirror in `/etc/apt/sources.list` that supports
  IPv6.
* Put `HandlePowerKey=ignore` in `/etc/systemd/logind.conf` to let the Power Key
  be handled by acpid.
* Added Greek locale by executing: `sudo locale-gen el_GR.UTF-8`.
* Disabled time-dependent file system checking: `tune2fs -i 0 /dev/vda1`.
* Enabled count-dependent file system checking: `tune2fs -c 25 /dev/vda1`.
* Performed a full upgrade: `sudo apt-get update && sudo apt-get dist-upgrade`.
* Cleared the local apt reporistory: `sudo apt-get clean`.

## Kubuntu

Ubuntu Desktop is a default Kubuntu 14.04 LTS system. The following extra
configuration tasks where performed before running snf-image-creator:

* A user with username `user` and name `User` was added.
* Predictable Network Interface Names were disabled by appending `net.ifnames=0
  biosdevname=0` to `GRUB_CMDLINE_LINUX` in `/etc/default/grub` and re-running:
  `sudo update-grub`.
* Grub menu was unhidden by commenting out `GRUB_HIDDEN_TIMEOUT` and
  `GRUB_HIDDEN_TIMEOUT_QUIET` in `/etc/default/grub` and re-running:
  `sudo update-grub`.
* Changed resolution to 1024x768:
  * Added `GRUB_GFXMODE=1024x768` in `/etc/default/grub`.
  * Appended `video=1024x768` in the `GRUB_CMDLINE_LINUX_DEFAULT` variable of
    `/etc/default/grub`.
  * Created the file `/etc/X11/xorg.conf.d/40-monitor.conf` with the following content:
    ```
    Section "Monitor"
      Identifier "VGA-0"
      Option "PreferredMode" "1024x768"
    EndSection
    ```
* The following extra packages are installed:
  * The ACPI Daemon:`sudo apt-get install acpid`
  * The OpenSSH server:`sudo apt-get install openssh-server`
  * The Network Time Protocol daemon:`sudo apt-get install ntp`
* Put `managed=true` in `/etc/NetworkManager/NetworkManager.conf` to allow the
  Network Manager to manage all the interfaces.
* Used `ftp.cc.uoc.gr` Debian mirror in `/etc/apt/sources.list` that supports
  IPv6.
* Put `HandlePowerKey=ignore` in `/etc/systemd/logind.conf` to let the Power Key
  be handled by acpid.
* Installed x2goserver:
  ```
  sudo add-apt-repository ppa:x2go/stable
  sudo apt-get update
  sudo apt-get install x2goserver*
  ```
* Added Greek locale by executing: `sudo locale-gen el_GR.UTF-8`.
* Add Greek keyboard layout in KDE.
* Disabled time-dependent file system checking: `tune2fs -i 0 /dev/vda1`.
* Enabled count-dependent file system checking: `tune2fs -c 25 /dev/vda1`.
* Disabled guest session in lighdm: `sudo sh -c 'printf
  "[SeatDefaults]\nallow-guest=false\n" >
  /usr/share/lightdm/lightdm.conf.d/50-no-guest.conf'`.
* Performed a full upgrade: `sudo apt-get update && sudo apt-get dist-upgrade`.
* Cleared the local apt reporistory: `sudo apt-get clean`.

## OpenSUSE Desktop

This is a OpenSUSE 13.2 image with the following extra configurations:

* An unprivileged user with username `user` and name `User` was added during the
  installation process.
* Installed and configured acpid:
  * Put `HandlePowerKey=ignore` in `/etc/systemd/logind.conf`.
  * Run `zypper install acpid`.
* Configured ssh:
  * Installed yast2-sshd by running: `zypper install yast2-sshd`.
  * Started yast.
* Changed resolution to 1024x768:
  * Added `GRUB_GFXMODE=1024x768` in `/etc/default/grub`.
  * Appended `video=1024x768` in the `GRUB_CMDLINE_LINUX_DEFAULT` variable of
    `/etc/default/grub`.
  * Created the file `/etc/X11/xorg.conf.d/40-monitor.conf` with the following content:
    ```
    Section "Monitor"
      Identifier "VGA-0"
      Option "PreferredMode" "1024x768"
    EndSection
    ```
* Disabled time-dependent file system checking: `tune2fs -i 0 /dev/vda1`.
* Enabled count-dependent file system checking: `tune2fs -c 25 /dev/vda1`.
* Configured the NTP service from yast2.
* Installed x2goserver:
  * Added the x2go repository: `zypper ar -f
    obs://X11:RemoteDesktop:x2go/openSUSE_13.2 x2go`.
  * Run `zypper in x2goserver`.
* Installed GRUB in the MBR (it was on the first partition) from yast (`yast` ->
  `System` -> `BootLoader`).
* Enabled the Network Manager.
* Opened SSH, DHCP and DHCPv6 ports in the firewall.
* Performed a full upgrade: `zypper update`.
* Cleaned the local caches: `zypper clean`.

## OpenSUSE Server

This is a OpenSUSE Leap 42.2 image with the following extra configurations:

* During the installation process:
  * The EXT4 filesystem was used instead of Btrfs.
  * GRUB2 was installed in the MBR.
  * The timezone was set to Europe/Greece.
  * An unprivileged user with username `user` and name `User` was added.
  * Firewall and SSH services were enabled and the SSH port was opened.
* Installed and configured acpi:
  * Put `HandlePowerKey=ignore` in `/etc/systemd/logind.conf`.
  * Run `zypper install acpi`.
* Changed GRUB resolution to 1024x768:
  * Added `GRUB_GFXMODE=1024x768` in `/etc/default/grub`.
  * Appended `video=1024x768` in the `GRUB_CMDLINE_LINUX_DEFAULT` variable of
    `/etc/default/grub`.
* Disabled time-dependent file system checking: `tune2fs -i 0 /dev/vda1`
* Enabled count-dependent file system checking: `tune2fs -c 25 /dev/vda1`
* Configured the NTP service from yast2 (`yast2` -> `Network Services` -> `NTP
  Configuration`).
* Enabled the Network Manager from yast2 (`yast2` -> `System` -> `Services
  Manager` -> `Network Manager`).
* Performed a full upgrade: `zypper update`.
* Cleaned the local caches: `zypper clean`.

## Oracle Linux

This is a minimal Oracle Linux 7.1 system. The following things have been
tweaked before feeding the image to snf-image-creator:

* Oracle's Unbreakable Enterprise Kernel has been installed.
* The following services were installed:
  * The ACPI Daemon: `yum install acpid`
  * The Network Time Protocol daemon: `yum install ntp`
  * The Network Manager: `yum install NetworkManager`
* The ACPI Daemon was enabled to run at boot:
  * `HandlePowerKey=ignore` was put in `/etc/systemd/logind.conf`.
  * The following were executed:
    ```
    service acpid start
    chkconfig acpid on
    ```
* The Network Time Protocol deamon was enabled to run at boot:
  ```
  service ntp start
  chkconfig ntpd on
  ```
* Removed the HWADDR line from /etc/sysconfig/network-scripts/ifcfg-eth0.
* Time dependent file system checking is disabled: `tune2fs -i 0 /dev/vda1`.
* Count-dependent file system checking is enabled: `tune2fs -c 25 /dev/vda1`.
* Unhiddened the GRUB menu.
* Changed the resolution to 1024x768:
  * Added `GRUB_GFXMODE=1024x768` in `/etc/default/grub`.
  * Appended `video=1024x768` in the `GRUB_CMDLINE_LINUX_DEFAULT` variable of
    `/etc/default/grub`.
* Did a full update: `yum upgrade`.
* Cleaned the yum cache: `yum clean all`.

## Windows 2008 R2

Windows 2008R2 is a default Windows 2008R2 Datacenter installation with the
following extra configurations performed before feeding the image to
snf-image-creator:

* All VirtIO drivers were added to the driver database by browsing to the VirtIO
  driver CD and doing: `pnputil -a *.inf` (maybe installing spice guest tools is
  enough. It seems to contain the needed drivers).
* "Do not show me this console at logon" for "Initial Configuration Tasks" was
  ticked.
* "Do not show me this console at logon" for "Server Manager" was ticked.
* Time and keyboard layout were set to Greek.
* Remote Desktop was enabled: `Control Panel->System->Remote
  Settings->Remote->Allow connections from computers running any version of
  Remote Desktop`.
* Pings were enabled: `netsh advfirewall firewall add rule name="ICMP Allow
  incoming V4 echo request" protocol=icmpv4:8,any dir=in action=allow`.
* Automatic restart on system failures was disabled:
  * Right-clicked on Computer and clicked Properties
  * Clicked on "Advanced system settings"
  * In the "Advanced" tab, in "Startup and Recovery" pressed "Settings"
  * Unticked "Automatically Restart"
* Disabled Shutdown Event Tracker:
  * Opened the Local Group Policy Editor: `GPEDIT.MSC`
  * Clicked: `Computer Configuration->Administrative Templates->System->Display Shutdown Event Tracker->Disabled`
* Enabled Aero Theme:
  * Enabled Desktop Experience Features: `Server Manager->Roles->Features->Add
    Features->Desktop Experience`
  * Started Themes Service: `Server Manager->Configuration->Services->Themes`
  * Enable Windows 7 theme: `Control Panel->Personalization->Aero
    Themes->Windows 7`
* Installed Mozilla Firefox.
* Used the Real-Time Clock: `C:\Windows\system32>bcdedit /set {default}
  USEPLATFORMCLOCK on`.
* Fixed the virtual memory size to 512MB: `Control Panel->System and
  Security->System->Advanced system
  settings->Performace->Settings->Advanced->Virtual memory->Change...`.
* Did a full update.

## Windows 2012/2012 R2

Windows 2012 is a default Windows 2012 Datacenter installation with the
following extra configurations performed before feeding the image to
snf-image-creator:

* All VirtIO drivers were added to the driver database by browsing to the VirtIO
  driver CD and doing: `pnputil -a *.inf` (maybe installing spice guest tools is
  enough. It seems to contain the needed drivers).
* Time and keyboard layout were set to Greek.
* Remote Desktop was enabled: `Control Panel->System->Remote
  Settings->Remote->Allow connections from computers running any version of
  Remote Desktop`.
* Remote Management was disabled:
  * `Server Manager->Local Server->Remote management->Disabled`
  * `Control Panel->Windows Firewall->Allow an app or feature through Windows Firewall`
  * Unticked: Windows Remote Management
* Pings were enabled: `netsh advfirewall firewall add rule name="ICMP Allow
  incoming V4 echo request" protocol=icmpv4:8,any dir=in action=allow`.
* Automatic restart on system failures was disabled:
  * Right-clicked on Computer and clicked Properties
  * Clicked on "Advanced system settings"
  * In the "Advanced" tab, in "Startup and Recovery" pressed "Settings"
  * Unticked "Automatically Restart"
* Disabled Shutdown Event Tracker:
  * Opened the Local Group Policy Editor: `GPEDIT.MSC`
  * Clicked: `Computer Configuration->Administrative Templates->System->Display
    Shutdown Event Tracker->Disabled`
* Enabled Desktop Experience: `dism /online /enable-feature /all
  /featurename:DesktopExperience`.
* Installed Mozilla Firefox.
* Used the Real-Time Clock: `C:\Windows\system32>bcdedit /set {default}
  USEPLATFORMCLOCK on`.
* Fixed the virtual memory size to 512MB: `Control Panel->System and
  Security->System->Advanced system
  settings->Performace->Settings->Advanced->Virtual memory->Change...`.
* Did a full update.

## FreeBSD

FreeBSD is a minimal FreeBSD 10 system with the following extra configuration
steps done:

* Loaded the VirtIO drivers before booting:
  ```sh
  cat >> /boot/loader.conf <<EOF
  virtio_load="YES"
  virtio_pci_load="YES"
  virtio_blk_load="YES"
  if_vtnet_load="YES"
  virtio_balloon_load="YES"
  EOF
  ```
* Changed block device names in `/etc/fstab` if needed: `sed -i.bak -Ee
  's|/dev/ada?|/dev/vtbd|' /etc/fstab`.
* Enabled ssh, ntpd and Greek keyboard:
  ```sh
  cat >> /etc/rc.conf <<EOF
  ssh_enable="YES"
  ntpd_enable="YES"
  keymap="el.iso07.kbd"
  EOF
  ```
* Permitted root login in ssh: `echo "PermintRootLogin yes" >>
  /etc/ssh/sshd_config`.
* Added Greek support in csh:
  ```sh
  cat >> /etc/csh.cshrc <<EOF
  setenv LANG "C"
  setenv LC_CTYPE "el_GR.UTF-8"
  setenv LC_COLLATE "el_GR.UTF-8"
  unsetenv LC_ALL LC_MESSAGES LC_MONETARY LC_NUMERIC LC_TIME
  EOF
  ```
* Performed a full update:
  ```sh
  freebsd-update fetch
  freebsd-update install
  ```

## CoreOS

CoreOS is a default CoreOS stable qcow2 image after having converted it to raw
and having shrunk the root filesystem like this:

```sh
# Download the image
wget http://stable.release.core-os.net/amd64-usr/current/coreos_production_qemu_image.img.bz2
bunzip2 coreos_production_qemu_image.img.bz2
# Convert it to raw
qemu-nbd -c /dev/nbd0 coreos_production_qemu_image.img
dd if=/dev/nbd0 of=coreos-<version>-1-x86_64.diskdump
qemu-nbd -d /dev/nbd0
# Shrink the file system
kpartx -a /srv/okeanos/coreos-<version>-1-x86_64.diskdump
resize2fs -M /dev/mapper/loop0p9
kpartx -d /srv/okeanos/coreos-<version>-1-x86_64.diskdump
# Shrink the partition
cgpt -i 9 -s <new_root_size>  /srv/okeanos/coreos-<version>-1-x86_64.diskdump
# Shrink the image
truncate -s (<last_root_sector>+1+4096)*512 /srv/okeanos/coreos-<version>-1-x86_64.diskdump
# Fix GPT table
gdisk -l /srv/okeanos/coreos-<version>-1-x86_64.diskdump
```
