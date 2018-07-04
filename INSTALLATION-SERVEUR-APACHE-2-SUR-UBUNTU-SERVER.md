# Installation du serveur Apache 2 sur le serveur Ubuntu  
>  
>  
> __Mettre à jour les paquets__  
> sudo apt update | sudo apt upgrade -y  
>  
> __Installer Apache 2__  
> sudo apt install apache2  
>  
> __Ajuster le firewall pour permettre les requêtes http__  
> sudo ufw app list _//pour lister les applications_  
>  
> __Vous obtenez quelque chose comme :__  
> Available applications :  
>    Apache  
>    Apache Full  
>    Apache Secure  
>    OpenSSH  
>  
> __Afficher les informations sur Apache Full__
> sudo ufw app info "Apache Full"  
>  
> __On obtient quelque chose comme :__  
> Profile: Apache Full  
> Title: Web Server (HTTP,HTTPS)  
> Description: Apache v2 is the next generation of the omnipresent Apache web server.  
>  
> Ports:  
> 80,443/tcp  
>  
> __Ensuite, vous pouvez vérifier avec votre navigateur en faisant la requête suivant :__  
> http://adresseip  
>  
## #Sources
> https://www.digitalocean.com/community/tutorials/how-to-install-linux-apache-mysql-php-lamp-stack-ubuntu-18-04  



