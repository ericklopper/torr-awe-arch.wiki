https://www.youtube.com/watch?v=0WBB8v-tiz8
TODO:
Install VIM
Set VIM Customs
Create ALIASES
  vi = vim
Make the command line work like VIM

Notes:
EFI Hex Code ef00

1. Install VIM
  $ pacman -S vim
2. Copy over .vimrc and .bashrc
3. Edit /etc/pacman.conf
  $ vim /etc/pacman.conf
    # Misc options
      # add
        ILoveCandy
      # un comment
        UseSyslog 
        Color
        TotalDownload
        CheckSpace
        VerbosePkgLists
    # REPOSITORIES
      # add
        [archlinuxfr]
        SigLevel = Never
        Server = http://repo.archlinux.fr/$arch
      # un comment
        [multilib]
        Include = /etc/pacman.d/mirrorlist
4. Update 
  $ pacman -Syu
5. Add base user
  $ useradd -m -g users -G wheel,storage,power -s /bin/bash tyrant
  $ passwd tyrant
6. Setup sudoers in /etc/sudoers
  $ EDITOR=vim visudo
    # add user and set privileges
      tyrant ALL=(ALL) ALL
    # un comment 
      %wheel ALL=(ALL) ALL
      %sudo ALL=(ALL) ALL
7. Install bash-completion
  $ pacman -S bash-completion
_____________________________________
BOOT Setup
8. Check if EFI is available:
  $ mount -t efivarfs efivarfs /sys/firmware/efi/efivars
9. BootCTL installation
  $ bootctl install
    ## Ensure that /dev/sda1 (the efi partition) is mounted to /boot otherwise this wont work
10. Get the UUID of the EFI partition
  $ blkid -s PARTUUID -o value /dev/sda1 ## or whatever the EFI partition is set to
    ## Note down the UUID for later use
11. Create and edit arch.conf boot entry file
  $ vim /boot/loader/entries/arch.conf
    # add
      title Arch Linux
      linux /vmlinuz-linux
      initrd /initramfs-linux.img
      options root=PARTUUID=b910c622-209f-4bde-98ee-e3962148c478 rw ## the PARTUUID previously generated will replace the one here
12. If required setup Intel-Ucode
  $ pacman -S intel-ucode
13. Add to arch.conf bootloader
  $ vim /boot/loader/entries/arch.conf
    # add
      initrd /intel-ucode.img
    # on the line before
      initrd /initramfs-linux.img


