If you need to chroot into your current system, to do maintenance work these are the steps.

These steps presumes you used the guide in this wiki to install, without dual boot. If you do not have the same partition map as the guide gives you (creative while following the guide, or you just stumbled upon this page), you can use lsblk to list your partitions. Look for the root luks partition.

Chroot is when you want to run commands as if you had a different root (/) partition. Like if you are booting from a Live environment (USB or CD) and want to run commands to rescue your installed system.

After you booted the USB you want to open the luks partition. This will create a mapper we can mount. You will be asked to enter your password. You may want to replace mmcblk0p2 with your luks partition if you didn't follow the guide.

    cryptsetup luksOpen /dev/mmcblk0p2 luks  

Mount the swap for good measure.

    swapon /dev/mapper/rootvg-swap  

Then mount the root to /mnt

    mount /dev/mapper/rootvg-root /mnt

Then you will want the rest of your partitions mounted. The guide has /home as its own parititon.

    mount /dev/mapper/rootvg-home /mnt/home  

/boot cannot be inside luks, so if you do not have the same partition map as the guide, use lsblk to see what paritions you have.

    mount /dev/mmcblk0p1 /mnt/boot  

Finally you want to chroot into your enviornment.

    arch-chroot /mnt /usr/bin/zsh  