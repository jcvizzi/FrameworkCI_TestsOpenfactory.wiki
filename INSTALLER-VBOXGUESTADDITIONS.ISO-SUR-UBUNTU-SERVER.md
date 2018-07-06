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
## #Sources
> https://www.ubuntuupdates.org/ppa/virtualbox.org_contrib
