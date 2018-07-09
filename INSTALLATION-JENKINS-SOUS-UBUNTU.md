# INSTALLATION DE JENKINS SOUS UBUNTU  

## 1. Préparer l'envionnemement de travail de Jenkins

> _Nous avons besoin de le mettre en réseau par pont pour que le serveur virtuel ait sa propre ip et autorise l'entrée et la sortie via http (vérification par ping, 8.8.8.8 int.-->ext. et ip serveur (10.xx.xx.xx) ext. --> int.). Puis, il nous faut lancer le script suivant :  
> #! /bin/bash

>### #Mettre à jour le serveur  
>sudo apt update && sudo apt dist-upgrade -y  
>  
>### #Installer le serveur vnc qui installe xserver and nous facilite l'accès au serveur.  
>sudo apt-get install xorg tightvncserver -y  
> _Utilité non démontrée...._
>  
>### #Installer java 8 nécessaire au fonctionnement de Jenkins - _déjà intégré à Ubuntu Server 18.04_
> sudo apt-get install openjdk-8-jre -y  
> _Pour information,_ https://jenkins.io/blog/2018/06/08/jenkins-java10-hackathon/. Dans l'attente d'un développement de Jenkins compatible avec OpenJDK 11, le retirer du serveur pour éviter sa mise à jour.  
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
>### #Installer Python
> sudo apt-get install python -y
>  
>### #Installer Pip
> sudo apt-get install python-pip -y
>  
>### #Installer Python-Jenkins
> sudo pip install python-jenkins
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
>### #Accéder à votre serveur virtuel via un navigateur de la machine hôte et le port 8080 pour ouvrir Jenkins
> Pour commencer avec Jenkins, ouvrir dans votre client hôte, un navigateur avec l'ip serveur et le port 8080. Exemple: http://http://adresseIP:8080. Puis, se connecter avec votre identifiant et la clé administrateur.
Paramétrer et créer votre utilisateur administrateur.  


## # Sources
 * https://www.serverlab.ca/tutorials/linux/administration-linux/how-to-install-jenkins-on-ubuntu-18-04-bionic-beaver/
 * https://wiki.jenkins.io/display/JENKINS/Installing+Jenkins+on+Ubuntu
 * https://jenkins.io/doc/book/installing/#debian-ubuntu
 * https://pkg.jenkins.io/debian-stable/
 * https://pkg.jenkins.io/debian/
 * https://linuxconfig.org/how-to-install-java-on-ubuntu-18-04-bionic-beaver-linux
 * https://www.digitalocean.com/community/tutorials/how-to-install-jenkins-on-ubuntu-16-04
 * https://medium.com/dev-blogs/step-by-step-guide-to-install-jenkins-on-ubuntu-16-04-fba5f32ed402
 * https://doc.ubuntu-fr.org/systemd
 * https://python-jenkins.readthedocs.io/en/latest/
 * http://www.alexconrad.org/2011/10/jenkins-and-python.html
 * https://jenkins.io/solutions/python/
 * https://wiki.jenkins.io/display/JENKINS/Installing+Jenkins#InstallingJenkins-InstallationWizard
 * https://plugins.jenkins.io/
 * https://www.blazemeter.com/blog/top-jenkins-plugins-you-cant-miss-in-2018
 * http://morschi.com/2015/07/22/setup-jenkins-to-build-python-projects-with-tests/
 * https://zeroturnaround.com/rebellabs/top-10-jenkins-featuresplugins/

## 2. Premiers tests  
> fichierTest.py et testScript1.sh  

## # Sources
 * https://tara.com.np/my-first-hello-world-python-script-build-running-on-jenkins/
 * https://jenkins-le-guide-complet.github.io/html/book.html

## 3. Premiers tests (suite)  
>### #Installer virtualenv  
> sudo apt install virtualenv  
>  
>### #Créer un nouvel environnement virtuel pour Python3
> virtualenv -p python3 myvenv  
>  
>### #Activer le nouvel environnement myvenv (pour désactiver, deactivate myvenv)
> source myvenv/bin/activate  
>  
>### #Installer Python3-pip
> sudo apt-get install python3-pip -y
>  
>### #Installer requests avec pip3  
> pip3 install requests  
>  
> Création d'un item, nouveau projet, jenkinsFileExample1
> Github/branch : https://github.com/jcvizzi/FrameworkCI_TestsOpenfactory.git, example1Branch
> example1.py  


## # Sources
 * https://www.twilio.com/blog/2016/12/http-requests-in-python-3.html
 * https://stackoverflow.com/questions/990754/how-to-leave-exit-deactivate-a-python-virtualenv
 * http://python-guide-pt-br.readthedocs.io/fr/latest/dev/virtualenvs.html

## 4. Tests sur le blog Django de Juan Wolf  
  
> _Après installation des outils, installation du code source sur /var/www/html :_  
> git clone https://github.com/juanwolf/django_blog.git  
  
> _Création d'un environnement virtuel pour python 3_  
> _Installation de la base de données PostgreSQL__  
  
## # Sources  
 * https://github.com/juanwolf/django_blog  
 * https://blog.juanwolf.fr/post/programming/continuous-integration-django-jenkins/
 * https://www.digitalocean.com/community/tutorials/how-to-install-and-use-postgresql-on-ubuntu-18-04  
 * https://doc.ubuntu-fr.org/postgresql  
 * https://www.postgresql.org/docs/10/static/app-dropuser.html  
 * https://docs.sentry.io/server/config/
>  
>  
> ***************************************************************************************** 
## 5. Pipeline  
> Créer ses propres vues  

## # Sources
 * https://jenkins.io/doc/book/pipeline/getting-started/

## 6. Gestion des vues  
> Créer ses propres vues  

## # Sources
 * http://www.jouvinio.net/wiki/index.php/Gestion_des_vues_Jenkins