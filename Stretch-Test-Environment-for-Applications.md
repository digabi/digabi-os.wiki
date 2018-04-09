This page explains how to create a Debian Stretch installation for testing application compatibility for DigabiOS/Finnish Matriculation Examination test environment.

# Install Debian Stretch

 * Download "debian-9.4.0-amd64-netinst.iso"
 * Install (not Graphical Install)
 * Install language: English, Locale: United States, Keymap: Americal English (or whatever you decide)
 * If you're installing the system on a removable USB media connect the pendrive at this point
 * give a hostname (e.g. `debian`) and domain (e.g. empty), user information and timezone
 * Partitioning method: manual, create a primary ext4 filesystem with / as mountpoint (no swap!)
 * If you're installing the system on a removable USB media your target is probably the last disk (e.g. /dev/sdc)
 * Select mirrors etc.
 * Software selection: select only "standard system utilities"
 * Install GRUB to master boot record (be careful when selecting the device)
 * Reboot and log in as root

## If you installed to USB-pendrive and have problems booting

### Your workstations has UEFI boot

Your EFI boot menu should contain entry `debian`. Use this instead of the physical device.

Reinstall grub:

 * Boot with installation media to rescue mode (select the device you just created, e.g. /dev/sdc1)
 * Use Reinstall GRUB boot loader > Reboot the system

Reinstall grub, another version:
 * Boot with installation media to rescue mode (select the device you just created, e.g. /dev/sdc1)
 * Execute shell in /dev/sdX1
 * `grub-install /dev/sdX`
 * `exit` and Reboot the system

Booting results "Gave up waiting for root file system device" -> BusyBox prompt
 * You need to edit the device path of the root fs manually
 * Reboot to grub menu
 * Make sure the `Debian GNU/Linux` is highlighted
 * Press `e`
 * Search for `linux /boot/vmlinuz-XXXX-amd64 root=/dev/sdX1 ro quiet` and edit `/dev/sdX1` (e.g. was `/dev/sdc1` -> `/dev/sdb1`)
 * Press `F10` to boot

## After you've got your installation running

Here comes the beef. The DigabiOS does not contain any hardware-specific xorg drivers and uses software rendering for 3D graphics. By default xorg used hardware rendering so we must eliminate this.

After following procedure the only xorg driver package should be `xserver-xorg-video-vesa`:

 * Log in as root
 * `apt-get install xfce4 mesa-utils aptitude`

 * `aptitude purge xserver-xorg-video-all` and accept the install suggestion (note the package which gets installed here)
 * `apt-get install xserver-xorg-video-vesa`
 * `apt-get purge xserver-xorg-video-trident` (or whatever package was automatically installed when purging xserver-xorg-video-all)

When entering `dpkg -l "xserver-xorg-video-*" | grep "^ii"` you should see only `xserver-xorg-video-vesa`.

Now we need to create xorg configuration to disable hardware acceleration. If you move the installation to a new hardware you must recreate the configuration.
 
 * `Xorg :1 -configure`
 * `mv /root/xorg.conf.new /etc/X11/xorg.conf`

 * Edit configuration: `nano -w /etc/X11/xorg.conf`
 * Check all "Device" sections (there is one entry for each display card you have). You need to specify `modesetting` driver and set `AccelMethod`:
 * `Driver "modesetting"`
 * `Option "AccelMethod" "none"`

 * Save (Ctrl-X etc) and reboot: `reboot`
