# Installation Selenium sur serveur Ubuntu  

## 1. Préparer l'environnement de travail de Selenium  
Selenium a besoin d'une interface bureau (lxde-core pour une version allégée pour Ubuntu), d'un accès réseau facilitant la prise en main via la souris et le clavier (TightVNC), d'un navigateur (firefox) et de Java pour fonctionner. Aussi, il nous faut lancer le script suivant :  
> #!/bin/bash
>
>### #Mettre à jour le serveur
>sudo apt update && sudo apt dist-upgrade -y
>
>sudo apt-get install lxde-core -y
>
>### #Installer le serveur vnc qui installe xserver and nous facilite l'accès au serveur.
>apt-get install xorg tightvncserver -y
>
>### #Installer firefox qui va être utilisé pour les tests selenium
>sudo apt-get install firefox -y
>
>### #Installer java nécessaire au fonctionnement de selenium
>sudo apt-get install openjdk-8-jre -y
>
>### #Installer php pour nos tests qui seront écrit en PHP
>sudo apt-get install php7.2-cli php7.2-curl php7.2-zip php7.2-mbstring -y
>
>### #Installer le pilote de firefox ([dernière version](https://github.com/mozilla/geckodriver/releases)) que les tests utiliseront pour firefox
>wget https://github.com/mozilla/geckodriver/releases/download/v0.20.1/geckodriver-v0.20.1-linux64.tar.gz  
>tar --extract --gzip --file gecko*  
>sudo mv -i geckodriver /usr/bin/.  
>
>
_A vérifier : il doit être possible de télécharger Lubuntu qui contient par défaut lxde ce qui évite l'installation de lxde séparément._
>
>
## 2. Installer le serveur standalone Selenium  
>### #Créer un dossier "selenium" dans "Desktop"  
> cd Desktop  
> mkdir selenium  
> cd selenium  
> wget [http://selenium-release.storage.googleapis.com/3.12/selenium-server-standalone-3.12.0.jar](http://selenium-release.storage.googleapis.com/3.12/selenium-server-standalone-3.12.0.jar)  

_Pour une version à jour voir [https://www.seleniumhq.org/download/](https://www.seleniumhq.org/download/)_  

>### #Installer le pilote web php de Facebook  
> composer require facebook/webdriver  
>  
>### #Installer Java 11 - _déjà intégré à Ubuntu Server 18.04_  
> sudo apt-get install openjdk-11-jre -y  
>
>### #Lancer le serveur standalone de Sélénium
> java -jar selenium-server-standalone-3.12.0.jar
>
  
_Selenium est en marche et utilise le port 4444._


## Sources
 * [http://blog.programster.org/getting-started-with-selenium-testing-using-php](http://blog.programster.org/getting-started-with-selenium-testing-using-php)
 * [http://blog.programster.org/configuring-headless-server-for-selenium-testing](http://blog.programster.org/configuring-headless-server-for-selenium-testing)
 * [https://doc.ubuntu-fr.org/lxde](https://doc.ubuntu-fr.org/lxde)
 * [https://knowledgelayer.softlayer.com/learning/tightvnc-server-ubuntu-1604](https://knowledgelayer.softlayer.com/learning/tightvnc-server-ubuntu-1604)
 * [https://stackoverflow.com/questions/49507160/how-to-install-jdk-10-under-ubuntu](https://stackoverflow.com/questions/49507160/how-to-install-jdk-10-under-ubuntu)

