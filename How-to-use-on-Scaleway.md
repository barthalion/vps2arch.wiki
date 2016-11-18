# How to use on Scaleway (x86_64)

Only tested on Ubuntu 16.04 image (default one)

As root:
* Launch vps2arch:  
`wget http://git.io/vps2arch`  
`chmod +x vps2arch`  
`./vps2arch -b none -m http://archlinux.mirrors.ovh.net/archlinux`
* Don't reboot now!
* Make systemd-networkd to use DHCP:  
`rm -f /etc/systemd/network/default.network`
* Don't permit root login without ssh key:  
`sed -i '/^PermitRootLogin /d' /etc/ssh/sshd_config`
* Apply Scaleway customizations:  
`curl -qL https://j.mp/scw-skeleton | FLAVORS=common,feature-motd,systemd DL=curl bash -e`  
`pacman -S wget`  
`systemctl enable /etc/systemd/system/scw-*.service`  
* Fix permissions (should be fixed by Scaleway):  
`touch /root/.ssh/authorized_keys`  
`chmod 0600 /root/.ssh/authorized_keys`  
`chmod 0750 /root`
* _(Optional) Cleanup useless linux package:_  
`pacman -Rcsu linux`
* Hard-Reboot:  
`sync ; reboot -f`