# Installation Selenium sur serveur Ubuntu  

## 1. Préparer l'environnement de travail de Selenium  
Selenium a besoin d'une interface bureau (lxde-core pour une version allégée pour Ubuntu), d'un accès réseau facilitant la prise en main via la souris et le clavier (TightVNC), d'un navigateur (firefox) et de Java pour fonctionner. Aussi, il nous faut lancer le script suivant :  
> #!/bin/bash
>
>### #Mettre à jour le serveur
>sudo apt update && sudo apt dist-upgrade -y
>
>### #Installer le bureau, un des plus légers, lxde
>sudo apt-get install lxdm lxde-core xfonts-base xserver-xorg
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
 * http://blog.programster.org/configuring-headless-server-for-selenium-testing
 * https://doc.ubuntu-fr.org/lxde
 * https://knowledgelayer.softlayer.com/learning/tightvnc-server-ubuntu-1604
 * https://stackoverflow.com/questions/49507160/how-to-install-jdk-10-under-ubuntu
 * https://www.swtestacademy.com/selenium-webdriver-api/
 * https://www.mindmeister.com/fr/280141421/selenium-2-webdriver-commands
> _Selenium 2 WebDriver Commands_  
 * https://github.com/facebook/php-webdriver/blob/community/README.md
 * https://facebook.github.io/php-webdriver/1.1.0/Facebook/WebDriver.html
> _Fonctions de l'API webdriver_  
 * https://gist.github.com/aczietlow/7c4834f79a7afd920d8f
> _Utilisation des fonctions de l'API webdriver_

## # Autre pilote php pour Selenium
## Sources
 * https://stackoverflow.com/questions/39719367/how-to-setup-and-run-selenium-with-phpstorm
 * https://github.com/minkphp/docs/blob/master/index.rst
 * https://medium.com/@blanselle/le-combo-behat-mink-selenium-pour-tester-son-application-symfony-6248043eb3d9
 * https://www.youtube.com/watch?v=MZ4laramYNs
 * https://www.youtube.com/watch?v=554KH7Ok1tA


## 3. Installer le WebDriver Selenium en Python  
>_En conservant la configuration précédente :_
>### #Installer pip  
> sudo apt install pip  
>### #Installer le pilote Python  
> pip install -U selenium  
> _Vous trouverez des petits tests dans la documentation_
  

## Sources
 * https://pypi.org/project/selenium/
 * http://seleniumhq.github.io/selenium/docs/api/py/index.html
 * http://seleniumhq.github.io/selenium/docs/api/py/index.html#use-the-source-luke
 * http://selenium-python.readthedocs.io/
 *  https://seleniumhq.github.io/selenium/docs/api/py/webdriver_support/selenium.webdriver.support.expected_conditions.html
 * https://www.testingexcellence.com/css-selectors-selenium-webdriver/
 * https://stackoverflow.com/questions/21350605/python-selenium-click-on-button
 * https://stackoverflow.com/questions/15397483/how-do-i-set-browser-width-and-height-in-selenium-webdriver
 * https://www.testingexcellence.com/css-selectors-selenium-webdriver/
 * http://www.seleniumeasy.com/selenium-tutorials/css-selectors-tutorial-for-selenium-with-examples
 * http://artoftesting.com/automationTesting/css-selector-in-selenium-webdriver.html
> _Pour trouver un élément dans une liste
 * https://www.youtube.com/watch?v=2t7HwIXlMDs
> _Pour créer des exceptions avec Selenium
 * https://www.linkedin.com/pulse/selenium-using-python-how-locate-element-web-page-when-swaraj-shimpi/
 * http://indexerror.net/2367/comment-selectionner-avec-selenium-python-terme-exact-dans
 * https://pythonspot.com/selenium-click-button/
 * https://sqa.stackexchange.com/questions/29149/how-to-find-element-with-find-element-by-xpath-multiple-names-selenium
 * https://stackoverflow.com/questions/29361133/expected-conditions-with-selenium
 * https://stackoverflow.com/questions/24011125/selenium-python-for-loop
 * https://stackoverflow.com/questions/35656110/python-selenium-if-string-contains-exact-match
 * https://stackoverflow.com/questions/15985339/how-do-i-get-current-url-in-selenium-webdriver-2-python

## 4. Enregistrer les résultats de tests et rendre compte des erreurs  
>  

## Sources
 * https://community.microfocus.com/borland/test/silk_test/b/weblog/posts/advanced-logging-for-your-selenium-tests-with-python

## 5. Définition des fonctions utiles aux tests  



## # Sources  
 * http://www.python-simple.com/python-modules-autres/date-et-temps.php
 * https://www.science-emergence.com/Articles/Obtenir-la-date-et-lheure-courante-avec-python/
 * http://www.pythonforbeginners.com/files/with-statement-in-python
 * https://programminghistorian.org/en/lessons/working-with-text-files
 * https://stackoverflow.com/questions/9284507/create-text-document-python
 * http://apprendre-python.com/page-apprendre-creer-fonction-en-python
 * http://www.pythonforbeginners.com/files/reading-and-writing-files-in-python
 * http://www.courspython.com/fonctions.html




## Annexe. Installer un service d'envoi de mails sous Ubuntu 18.04 : Postfix  
>  sudo apt install postfix  
>  __The user interface will be displayed. On each screen, select the following values:__  
>  Internet Site  
>  mail.example.com  
>  steve  
>  mail.example.com, localhost.localdomain, localhost  
>  No  
>  127.0.0.0/8 [::ffff:127.0.0.0]/104 [::1]/128 192.168.0.0/24  
>  0  
>  +  
>  all  

## Sources
 * https://help.ubuntu.com/lts/serverguide/postfix.html.en
 * https://help.ubuntu.com/lts/serverguide/certificates-and-security.html.en