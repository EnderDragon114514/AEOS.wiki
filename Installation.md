# AEOS Installing Guide
1. Download an offial release from the [release page](https://github.com/EnderDragon114514/AEOS/releases), or build an image following to the [building manual]()

### For Floppy disk users:
Use tools like `dd` to flash the floppy disk image(offical format is raw) to your floppy disk,and boot it up

### For GRUB users:
1. Make sure you can use the module `memdisk` by `insmod memdisk`

2. Configure your grub configuration in `/boot/grub/grub.cfg`

Add these things into any boot categories:
```ini
insmod memdisk
kernel /PATH/TO/YOUR/MEMDISK
initrd16 /PATH/TO/AEOS/BOOTDISK
```

### For WePE users:
1. Edit `WEPE64.INI` or `WEPEMENU.INI`(Select the one that fits your installation)

2. Add these things below to the configuration file:
```ini
title AEOS Ramdisk Edition Boot
map --mem /PATH/TO/YOUR/AEOS/BOOTDISK (fd0)
map --hook
chainloader (fd0)+1
rootnoverify (fd0)
```

## WARNING:NEVER DIRECTLY USE `dd` TO FLASH THE FLOPPY IMAGE TO A USB DISK OR SD CARD, BECAUSE THIS HOW MY MICROSD CARD DIE!