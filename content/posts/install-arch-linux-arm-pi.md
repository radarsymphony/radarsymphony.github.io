---
title: Install Arch Linux ARM on Raspberry Pi 4B
date: 2024-01-31
draft: true
type: post
showTableOfContents: true
tags: []
---


```bash
ls /sys/class/net
```
wifi interface listed, so moved on.

```bash
pacman-key --init
pacman-key --populate archlinuxarm
pacman -Syu --noconfirm
```

- Make mkinitcpio error? (re-ran `mkinitcpio -P` and same error) 
```
==> Creating gzip-compressed initcpio image: '/boot/initramfs-linux-fallback.img'
==> WARNING: errors were encountered during the build. The image may not be complete.
error: command failed to execute correctly
(15/15) Reloading system bus configuration...
```

- `reboot`
- Login again via SSH
- https://wiki.archlinux.org/title/installation_guide
- `ln -sf /usr/share/zoneinfo/America/Vancouver /etc/localtime`
- 

```
sudo pacman -S --needed base-devel git
cd /opt 
sudo mkdir yay
sudo chown grey:grey yay
git clone https://aur.archlinux.org/yay.git
cd yay/
makepkg -si
yay -S docker docker-compose htop monit rclone rsync wget curl ncdu nmap bash-completion lm_sensors jq etckeeper fail2ban inetutils vim 
```



```
    1  ls /sys/class/net
    2  dmesg|grep "xhci_hcd"
    3  pacman-key --init
    4  pacman-key --populate archlinuxarm
    5  pacman -Syu --noconfirm
    6  pacman -Syu --noconfirm
    7  mkinitcpio -P
    8  reboot
    9  localectl list-keymaps
   10  env
   11  pacman -Ss kitty
   12  pacman -S kitty-terminfo
   13  exit
   14  less /etc/fstab
   15  localectl list-keymaps
   16  timedatectl
   17  ln -sf /usr/share/zoneinfo/America/Vancouver /etc/localtime
   18  ls -al /etc/localtime
   19  hwclock --systohc
   20  hwclock --verbose --systohc
   21  vi /etc/locale.gen
   22  locale-gen
   23  vi /etc/locale.conf
   24  hostnamectl hostname etude
   25  mkinitcpio -P
   26  passwd
   27  useradd -m -G wheel -s /bin/bash grey
   28  passwd grey
   29  ls /home
   30  passwd alarm
   31  pacman -S sudo
   32  visudo
   33  su grey
```

![[Pasted image 20240130232841.png]]
# Similar issues
- https://archlinuxarm.org/forum/viewtopic.php?t=16212
- https://archlinuxarm.org/forum/viewtopic.php?t=16366
- https://github.com/raspberrypi/linux/issues/4963
# Resources
- https://archlinuxarm.org/platforms/armv8/broadcom/raspberry-pi-4
- https://gist.github.com/XSystem252/d274cd0af836a72ff42d590d59647928
- https://kiljan.org/2021/05/28/64-bit-arch-linux-arm-on-a-raspberry-pi-4-model-b-with-8-gb-of-ram-may-2021-update/
- https://kiljan.org/2023/11/24/arch-linux-arm-on-a-raspberry-pi-5-model-b/
- https://archlinuxarm.org/packages/aarch64/uboot-raspberrypi