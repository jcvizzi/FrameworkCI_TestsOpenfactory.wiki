# INSTALLATION DE JENKINS SOUS UBUNTU  

## 1. Préparer l'envionnemement de travail de Jenkins

> _Nous avons besoin d'une interface bureau (lxde-core pour une version allégée pour Ubuntu), d'un accès réseau facilitant la prise en main via la souris et le clavier (TightVNC), d'un navigateur (firefox) et de Java pour fonctionner. Aussi, il nous faut lancer le script suivant :  
> #! /bin/bash

>### #Mettre à jour le serveur  
>sudo apt update && sudo apt dist-upgrade -y  
>  
>### #Installer le bureau, un des plus légers, lxde  
> sudo apt-get install lxdm lxde-core xfonts-base xserver-xorg  
> _INUTILE ?_  
>  
>### #Installer le serveur vnc qui installe xserver and nous facilite l'accès au serveur.  
>sudo apt-get install xorg tightvncserver -y  
>  
>### #Installer firefox qui va être utilisé pour les tests selenium  
>sudo apt-get install firefox -y
>  
>### #Installer java 8 nécessaire au fonctionnement de selenium - _déjà intégré à Ubuntu Server 18.04_
> sudo apt-get install openjdk-8-jre -y  
> _Pour information,_ https://jenkins.io/blog/2018/06/08/jenkins-java10-hackathon/  
>  
>### #Ajouter la clé pour le repository de Jenkins
> wget -q -O - https://pkg.jenkins.io/debian-stable/jenkins.io.key | sudo apt-key add -
>  
>### #Installer la version stable de Jenkins
> sudo apt-add-repository "deb https://pkg.jenkins.io/debian-stable binary/"
>  
>### #Installer Jenkins
> sudo apt install jenkins
>  
>### #Récupérer le mot de passe administrateur généré pendant l'installation
> sudo cat /var/lib/jenkins/secrets/initialAdminPassword
>  
>### #Démarrer Jenkins  
> systemctl start jenkins  
>  
>### #Vérifier le lancement  
> systemctl status jenkins  
>  

## # Sources
 * https://wiki.jenkins.io/display/JENKINS/Installing+Jenkins+on+Ubuntu
 * https://jenkins.io/doc/book/installing/#debian-ubuntu
 * https://pkg.jenkins.io/debian-stable/
 * https://linuxconfig.org/how-to-install-java-on-ubuntu-18-04-bionic-beaver-linux
 * https://doc.ubuntu-fr.org/systemd
