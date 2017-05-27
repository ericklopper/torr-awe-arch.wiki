chroot
Connect to a broken system via usb boot:

1. Boot up to a Arch (or other) Linux boot disk
2. Run 'lsblk' to list all drives and their partitions, and find the partitions that needs to be mounted:
  [1@2/]# lsblk
3. Use the output from 'lsblk' and mount the required partitions:
  [1@3/]# mount /dev/sda3 /mnt
    #_ If a new install /mnt and further drives need to be created with # mkdir 'mount name' _#
  [2@3/]# mount /dev/sda1 /mnt/boot
4. Use arch-chroot to enter / root
  [1@4/]# arch-chroot /mnt

!__FIN__!
Reference: https://wiki.archlinux.org/index.php/Change_root