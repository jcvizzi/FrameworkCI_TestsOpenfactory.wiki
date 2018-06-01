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
>sudo apt-get install xorg tightvncserver -y
>
>### #Installer firefox qui va être utilisé pour les tests selenium
>sudo apt-get install firefox -y
>
>### #Installer java 11 nécessaire au fonctionnement de selenium - _déjà intégré à Ubuntu Server 18.04_
> sudo apt-get install openjdk-11-jre -y  
>
>### #Installer php pour nos tests qui seront écrit en PHP
>sudo apt-get install php7.2-cli php7.2-curl php7.2-zip php7.2-mbstring
>
>### #Installer le pilote de firefox ([dernière version](https://github.com/mozilla/geckodriver/releases)) que les tests utiliseront pour firefox
>wget https://github.com/mozilla/geckodriver/releases/download/v0.20.1/geckodriver-v0.20.1-linux64.tar.gz  
>tar --extract --gzip --file gecko*  
>sudo mv -i geckodriver /usr/bin/.  
>rm geckodriver-v0.20.1-linux64.tar.gz
>
_A vérifier : il doit être possible de télécharger Lubuntu qui contient par défaut lxde ce qui évite l'installation de lxde séparément._
>
>
## 2. Installer le serveur standalone Selenium  
>### #Créer un dossier "selenium" dans "Desktop"  
> cd Desktop  
> mkdir selenium  
> cd selenium  
> wget http://selenium-release.storage.googleapis.com/3.12/selenium-server-standalone-3.12.0.jar  

_Pour une version à jour voir https://www.seleniumhq.org/download/_  

>### #Installer le pilote web php de Facebook  
> composer require facebook/webdriver  
>  
>
>### #Lancer le serveur standalone de Sélénium
> java -jar selenium-server-standalone-3.12.0.jar
>
_Inutile d'utiliser l'option -enablePassThrough false ([https://github.com/SeleniumHQ/selenium/issues/5385](https://github.com/SeleniumHQ/selenium/issues/5385)) car elle a été abandonnée à partir de la version 3.9 de Selenium. Elle permettait d'utiliser le langage W3C._  
_Selenium est en marche et utilise par défaut le port 4444._  
**Problème non résolu a "PHP Fatal error: Uncaught Facebook\WebDriver\Exception\UnknownCommandException: POST /session/0ed99b52-lf98-46d7-8f2c-ddc8a8057020/element//click"**  

## Sources
 * http://blog.programster.org/getting-started-with-selenium-testing-using-ph
 * [http://blog.programster.org/configuring-headless-server-for-selenium-testing
 * [https://doc.ubuntu-fr.org/lxde
 * [https://knowledgelayer.softlayer.com/learning/tightvnc-server-ubuntu-1604
 * [https://stackoverflow.com/questions/49507160/how-to-install-jdk-10-under-ubuntu](https://stackoverflow.com/questions/49507160/how-to-install-jdk-10-under-ubuntu)
 * [https://www.swtestacademy.com/selenium-webdriver-api/](https://www.swtestacademy.com/selenium-webdriver-api/)
 * [https://www.mindmeister.com/fr/280141421/selenium-2-webdriver-commands](https://www.mindmeister.com/fr/280141421/selenium-2-webdriver-commands)
> _Selenium 2 WebDriver Commands_  
 * [https://github.com/facebook/php-webdriver/blob/community/README.md](https://github.com/facebook/php-webdriver/blob/community/README.md)
 * [https://facebook.github.io/php-webdriver/1.1.0/Facebook/WebDriver.html](https://facebook.github.io/php-webdriver/1.1.0/Facebook/WebDriver.html)
> _Fonctions de l'API webdriver_  
 * [https://gist.github.com/aczietlow/7c4834f79a7afd920d8f](https://gist.github.com/aczietlow/7c4834f79a7afd920d8f)
> _Utilisation des fonctions de l'API webdriver_

## # Autre pilote php pour Selenium
## Sources
 * [https://stackoverflow.com/questions/39719367/how-to-setup-and-run-selenium-with-phpstorm](https://stackoverflow.com/questions/39719367/how-to-setup-and-run-selenium-with-phpstorm)
 * [https://github.com/minkphp/docs/blob/master/index.rst](https://github.com/minkphp/docs/blob/master/index.rst)
 * [https://medium.com/@blanselle/le-combo-behat-mink-selenium-pour-tester-son-application-symfony-6248043eb3d9](https://medium.com/@blanselle/le-combo-behat-mink-selenium-pour-tester-son-application-symfony-6248043eb3d9)
 * [https://www.youtube.com/watch?v=MZ4laramYNs](https://www.youtube.com/watch?v=MZ4laramYNs)
 * https://www.youtube.com/watch?v=554KH7Ok1tA


## 3. Installer le WebDriver Selenium en Python  
>### #Créer un dossier "selenium" dans "Desktop"  
> cd Desktop  

## Sources
 * https://pypi.org/project/selenium/
 * http://seleniumhq.github.io/selenium/docs/api/py/index.html
 * http://seleniumhq.github.io/selenium/docs/api/py/index.html#use-the-source-luke





