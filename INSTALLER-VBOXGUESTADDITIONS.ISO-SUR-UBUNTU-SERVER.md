# Installer VBoxGuestAdditions.iso
>  
> __Installer VirtualBox__  
> wget -q -O - http://download.virtualbox.org/virtualbox/debian/oracle_vbox_2016.asc | sudo apt-key add -
> 
>  
> sudo apt-get install vboxdrv
>  
> sudo apt-get install virtualbox-guest-additions-iso virtual-gest-utils
>  
> _vérifier_
> sudo apt-get build-essential linux-headers-`uname -r` dkms
> sudo sh -c 'echo "deb http://download.virtualbox.org/virtualbox/debian bionic non-free contrib" >> /etc/apt/sources.list.d/virtualbox.org.list'
>  

### A revoir *************
> __ >>> Plus simple, passer par le protocole ssh et utiliser le terminal local pour se connecter au serveur.__

>  
## #Sources
> https://www.ubuntuupdates.org/ppa/virtualbox.org_contrib  
> https://askubuntu.com/questions/958110/failed-to-start-lsb-virtualbox-linux-kernel-module  
> https://forum.ubuntu-fr.org/viewtopic.php?id=1891131
> https://askubuntu.com/questions/573596/unable-to-install-guest-additions-cd-image-on-virtual-box
> https://forums.virtualbox.org/viewtopic.php?f=3&t=82201
> https://doc.ubuntu-fr.org/virtualbox_additions_invite
> https://askubuntu.com/questions/920689/how-to-fix-modprobe-vboxdrv-error-in-virtualbox
> https://www.commentcamarche.com/faq/7576-virtualbox-installer-les-additions-client-dans-ubuntu
> https://doc.ubuntu-fr.org/virtualbox_additions_invite
