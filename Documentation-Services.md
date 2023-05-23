# Plateforme

## Connection

### Portal

Beaucoup d'action et de manipulation des services peuvent être fait à travers le portail azure. Pour s'y connecter il suffit de naviguer sur portal.azure.com et de s'identifier avec votre compte Microsoft liée à l'entreprise.

### Azure CLI

Pour installer le CLI azure afin de travailler sur les services azure dans une ligne de commande ou avec powershell il faut avoir à installer au préalable l'extension azure. Pour ce faire, il suffit de suivre la procédure détaillée sur ce [guide](https://learn.microsoft.com/en-us/cli/azure/install-azure-cli) Microsoft.

Une fois installé, il suffit de taper `az login` dans la ligne de commande. Si votre machine à un navigateur vous êtes redirigée sur celui-ci afin de vous connecter avec votre compte Microsoft. Si votre machine n'as pas de navigateur il est possible d'utiliser la commande `az login –use-device-code`. Cela vous permet de vous connecter en utilisant un navigateur sur une autre machine. Il suffit de naviguer sur _https://microsoft.com/devicelogin_ et d'entrer le code que vous a retourné la commande.

### Azure Container Registry

Pour se connecter au registre de conteneur azure il faut tout d’abord être connecter avec son compte azure. 

## Nouvel employer

### Ajout Active Directory

Cette section ne sera pas détaillée en vue du fait que nous n'avons pas eu accès à ces fonctionnalités en tant qu'étudiant de l'Ephec.

Pour plus d'information veuillez consulter _https://learn.microsoft.com/en-us/azure/active-directory/fundamentals/add-users-azure-active-directory_.

### RBAC

## Container

### Nouveau

Pour déployer un nouveau service dans le cloud azure sous forme d’instance de conteneur il faut d’abord avoir créé et tester en local le conteneur à déployer.

Une fois le Dockerfile correctement rédigée il faut d’abord build l’image du conteneur avec `docker build -t <nom du groupe de ressource.azurecr.io/<nom de l’image> <adresse relative du Dockerfile>`. Une fois que l’image est build il faut se connecter au cli azure et ensuite au registre de conteneur en suivant les étapes détaillées ci-dessus. Une fois connecter l’image peut être push sur le conteneur de registre avec la commande `docker push <nom du registre de conteneur.azurecr.io/<nom de l’image>`

### Mise a jour

Pour mettre à jour un conteneur il faut mettre à jour le Dockerfile qui le crée. Cela implique de changer le tag de l’image sur lequel se base le conteneur. `FROM exemple/exemple:1.1` deviendrait `FROM exemple/exemple:1.2` pour passer d’une version 1.1 a une version 1.2 de l’image de base.

Si le service requiert des changements au niveau de ses configurations il est important de le faire selon la documentation relative au service avant la prochaine étape.

Après avoir modifier le Dockerfile il faut rebuild l’image avec Docker : `docker build -t <nom du groupe de ressource.azurecr.io/<nom de l’image> <adresse relative du Dockerfile>`. Une fois build avec l’image correct il faut être connecter au registre de conteneur, voir plus haut. La nouvelle image peut ensuite être push sur le conteneur de registre avec la commande `docker push <nom du registre de conteneur.azurecr.io/<nom de l’image>`

Ces étapes ne détaille pas le tag de version à utiliser et cela utilisera donc le tag ‘latest’ automatiquement. Ce tag est le même que celui utilisé lors de la création des conteneurs. Cela permet de relancer le service avec la nouvelle image soit dans le portail azure soit dans le CLI avec `az container restart --name <le nom du conteneur> --resource-group <le nom du groupe de ressource`.


## Regle firewall

## Cost monitoring

## Verification Statut Services

# DNS

Changement config:
Acces config:
Pour changer la config ou autre fichier present sur le container en cours d'execution il suffit de se connecter via le cli azure avec la commande az container exec --resource-group RG_AdminII_2TM2-2 --name internal-resolver --exec-command "/bin/sh". Cela donne acces a un shell bash dans le conteneur ce qui permet de changer les fichiers de config. Les fichiers de configs sont dans le repertoire '/etc/bind`.

Root
  └── 📂etc
       └── 📂bind
            └── 📜named.conf
            └── 📜woodytoys.lab.zone
Pour le changer de maniere persistente il faut changer la configuration en local et rebuild l'image avec docker (l'image doit etre tag CRAdminII22TM22.azurecr.io/internal/internal-resolver. Ensuite il faut push l'image avec le tag "latest" sur le container registry "CRAdminII2TM22" avec la commande docker push CRAdminII22TM22.azurecr.io/internal/internal-resolver. La configuration local est dans le git sous Woodytoys/private/resolver

Woodytoys
    └── 📂Woodytoys
         └── 📂private
              └── 📂resolver
                   └── 📜named.conf
                   └── 📜woodytoys.lab.zone
                   └── 📜Dockerfile

Organisation config
Il y a deux fichier de configuration pour le resolver. "named.conf" qui definit le fonctionnement du service bind et "woodytoys.lab.zone" qui reprend les informations de la zone woodytoys.lab. Ces deux fichiers se trouvent dans /etc/bind sur le container et dans Woodytoys/private/resolver au niveau du git.

Pour rajouter un ressource record dans la zone il suffit de l'ajouter a la fin du fichier de zone en respectant la meme mise en forme.

Ajout record
De même que la config pour changer les données dans la zone dans le conteneur il faut se connecter sur le conteneur avec la commande az container exec --resource-group RG_AdminII_2TM2-2 --name internal-soa --exec-command "/bin/sh". Il suffit ensuite de modifier le fichier de zone qui se trouve sur /etc/bind/woodytoys.lab.zone. Une fois modifier le service peut etre relancer avec named restart.

Troubleshooting
Logs
Conteneur Les logs du conteneur sont accessiblent avec la commande az container logs --resource-group RG_AdminII_2TM2-2 --name internal-x x etant soa ou resolver en fonction du conteneur.
Pour voir en direct le STDOUT et le STDERR du conteneur il est possible de stream ces outputs a son cli local grace a la commande az container attach --resource-group RG_AdminII_2TM2-2 --name internal-x x etant soa ou resolver en fonction du conteneur.

Il est aussi possible de voir la liste des evenement qu'a subit le conteneur (cad pulling, started etc) avec la commande az container show --resource-group myResourceGroup --name internal-x x etant soa ou resolver en fonction du conteneur.

Pour plus d'informations a propos de ces commandes voir [la documentation azure](https://learn.microsoft.com/en-us/azure/container-instances/container-instances-get-logs).

Bind Les logs du service bind sont accesiblent dans le repertoir  /var/log/syslog du conteneur (voir acces config pour comment s'y connecter).
Nous travaillons sur des volumes pour avoir des logs persistent au dela du cycle de vie du conteneur.

Erreurs frequentes
Pour les conteneurs azure:

[azure](https://learn.microsoft.com/en-us/azure/container-instances/container-instances-troubleshooting)

Pour le resolver:

quand le resolver ne donne pas la bonne adresse ip ca peut etre du a un changement dans le réseau.
Si le resolver ne trouve aucun ressource record pour la zone woodytoys.lab c'est possible que la zone n'ai pas été charger. Pour voir cela il faut consulter les logs qui en donneront aussi la raison. Alternativement en etant connecter sur le conteneur la commande named-checkzone woodytoys.lab.zone donnera l'erreur.
Les clients peuvent chercher sur le mauvais serveur, dans ce cas il faut indiquer l'adresse ip du resolveur dans le fichier /etc/resolv.conf du client


# Web

## Interne

### Dossiers et fichier de configuration

Arborescence du dossier ./Woodytoys/private/web

```
./Woodytoys/private/web
                     ├── 📂 config
                              └── 📃 intranet.conf
                     └── 📂 sites
                              ├── 📂 php
                                       └──📃 index.php
                              └── 📂 html
```

Le Dockerfile est composé : 
```
# Image de base du server web 
# https://hub.docker.com/_/php
# Dans le section apache il y a plus d'explication sur cette image
# php:<version>-apache
FROM php:8.0-apache

# associer des commandes mysqli et sql dans l'image apache
RUN docker-php-ext-install mysqli pdo pdo_mysql && docker-php-ext-enable mysqli

#Création du répertoire log 
RUN mkdir /var/log/apache2/php

# Ajout des fichiers de configuration et du sites dans les dossiers adéquat 
COPY ./config/intranet.conf /etc/apache2/sites-available/
COPY ./sites/ /var/www/

# Désactivation du fichier de configuration du site par défaut
RUN a2dissite 000-default.conf
# Activation du fichier de configuration du site
RUN a2ensite intranet.conf
```

## Public

### Dossiers et fichier de configuration

Arborescence du dossier ./Woodytoys/public/web

```
./Woodytoys/public/web
                     ├── 📂 config
                              ├── 📂 sites
                                       ├── 📃 b2b.conf
                                       └── 📃 vitrine.conf
                              ├── 📃 ports.conf
                              └── 📃 apache2.conf
                     └── 📂 mysite
                              ├── 📂 php
                                       └──📃 index.php
                              └── 📂 html
                                       └──📃 index.html
```

Le Dockerfile est composé : 
```
# Image de base du server web 
# https://hub.docker.com/_/php
# Dans le section apache il y a plus d'explication sur cette image
# php:<version>-apache
FROM php:8.0-apache

# associer des commandes mysqli et sql dans l'image apache
RUN docker-php-ext-install mysqli pdo pdo_mysql && docker-php-ext-enable mysqli


#Créer des répertoires log pour les deux sites
RUN mkdir /var/log/apache2/html
RUN mkdir /var/log/apache2/php

#Configuration apache et des virtual hosts
# Ajout des fichiers de configuration et des sites dans les dossiers adéquat 
COPY ./mysite/ /var/www/
COPY ./config/ports.conf /etc/apache2/
COPY ./config/apache2.conf /etc/apache2/
COPY ./config/sites/b2b.conf /etc/apache2/sites-available/
COPY ./config/sites/vitrine.conf /etc/apache2/sites-available/

#Configuration resolution de nom interne
COPY ./resolv.conf /etc/

# Désactivation du fichier de configuration du site par défaut
RUN a2dissite 000-default.conf
# Activation des fichiers de configuration des sites
RUN a2ensite vitrine.conf   
RUN a2ensite b2b.conf
```

## Modification de la configuration 

Configuration | Données
--|-- 
Images de base | php:8.0-apache
Fichier configuration | Le fichier de configuration est séparé en plusieurs fichiers pour une distinction plus claire 
Virtual Hosting	 | Par noms car demander dans les consignes (possibles de le faire par ports mais beaucoup de modification
Ports | 80 (443 pour la sécurisation)
Logs | Création des dossiers pour une référence des erreurs
Servername utilisé | <ul><li> www.m2-2.ephec-ti.be</li><li>b2b.m2-2.ephec-ti.be </li><li>intranet.woodytoys.lab</li></ul>

### Fichiers et dossiers de configuration
* /etc/apache2/apache2.conf

Fichier qui contient la configuration globale d'apache2.

* /etc/apache2/sites-available

Dossier qui contient l'ensemble des configurations des différents Virtual Hosts des sites.

* /etc/apache2/sites-enabled

Dossier qui liste les configurations des différents Virtuals Hosts activés par des liens symboliques vers ces configurations.

* /etc/apache2/ports.conf

Fichier qui contient les instructions qui déterminent les ports TCP sur lesquels apache2 va écouter.

* /etc/apache2/mods-available

Dossier qui liste les modules qui sont disponibles pour la configuration globale d'apache.

* /etc/apache2/mods-enabled

Dossier qui liste les modules qui ont été activés avec les liens symboliques vers les modules activés.

* /etc/apache2/conf-available

Dossier qui contient les configurations des autres services disponibles.

* /etc/apache2/conf-enabled

Dossier qui liste les configurations des autres services disponibles par des liens symboliques vers leurs configurations.


### Procédures

#### Ajouter un site

##### Partie Apache

Pour ajouter un site, il faut ajouter le fichier du site dans un des dossiers html ou php. Ensuite il faut ajouter le fichier de configuration du site qui contient un Virtual Host.

Exemple de Virtual host:

```
<VirtualHost *:80>

        # Attribue une adresse mail d'un administrateur à contacter lors d'erreurs survenues au client.
        #ServerAdmin WoodyToys@contact.be
	ServerAdmin webmaster@localhost
        # Définit l'emplacement où récupérer les ressources HTML/PHP/CSS du site B2B à récupérer dans le dossier spécifié
        DocumentRoot /var/www/php/
        # La directive ServeName permet de pouvoir identifier le VirtualHost
        ServerName b2b.m2-2.ephec-ti.be
        # La directive ServerAlias définit une façon alternative au ServerName pour atteindre le site b2b
        ServerAlias b2b.m2-2.ephec-ti.be
        # Définit l'emplacement des erreurs survenues pour le client lors de l'accès au site b2b
        ErrorLog ${APACHE_LOG_DIR}/php/b2b_errors.log

        <Directory /var/www/php>
                # -Indexes : option permettant de pouvoir désactiver le listage du dossier courant
                # +FollowSymLinks : Active le suivi des liens symboliques
                #Options -Indexes +FollowSymLinks
                # Permet la configuration d'un .htaccess pour le virtualhost b2b
                AllowOverride All
        </Directory>

</Virtualhost>
```

Il faut faire attention pour le virtual hosting. Dans cette configuration, elle est fait par nom. Donc c’est le nom qui influence comment arriver à la page web. Il est possible de le faire par ports mais il faudra changer beaucoup de lignes de configurations. Il est important que le `ServerName` soit différent pour chacun.

Lorsque la configuration du fichier du Virtual Host est terminé, il faut dès lors inscrire la commande dans le Docker file:

* `RUN a2ensite <fichier de configuration(fichier.conf)>`

qui permet d'activer le lien de la configuration entre le fichier du Virtual Host et le serveur Apache. Ensuite il sera possible de voir si le site a bien été activé en listant les fichiers dans le dossier sites-enabled :

* `ls -l /etc/apache2/sites-enabled`

Cette procédure permet que le site soit configurer de manière permanente avec le cloud.

##### Partie DNS

Ensuite lorsque le virtual host du nouveau site web a été créé et que sa configuration est terminée, il faut le rajouter dans le fichier de zone du SOA externe ou interne selon l'accessibilité souhaitée. Il faut donc préciser l'adresse IP sur laquelle le site web est hébergé et lui attribuer un nom de domaine pour pouvoir le retrouver et le différencier des autres sites hébergés sur le même serveur. [Documentation DNS](https://github.com/BonheureAntoine/Admin-Systeme-2-Projet/wiki/Documentation-Services#dns)

exemple dans le SOA externe :

```
m2-2.ephec-ti.be. NS ns;

ns A 137.117.155.227;

[nomdedomaine] A [adresse IP du serveur hébergeant le site];
www.m2-2.ephec-ti.be. A 4.175.208.191;
b2b.m2-2.ephec-ti.be. A 4.175.208.191;
```

Ce qui donnera  => [nomdedomaine].m2-2.ephec-ti.be

_____

Ressource records utilisés :

@ => Raccourci du nom de domaine utilisé pour l'origine/root ($ORIGIN [nom de domaine])

NS => Nom du serveur autoritaire pour le domaine.

A => Attribution de l'adresse ipv4.

____

#### Configurer le serveur

Pour toutes configurations du serveur, il faut modifier le fichier `apache2.conf`. Nous avons pris le configuration de base du fichier car elle convient aux besoins demandés et à la configuration du Virtual Hosts utilisé. Nous ajoutons juste la configuration des différents Virtual Hosts via des fichiers de configuration.

Ensuite il faut le copier dans la configuration de l'image. Cette étape ce fait dans Docker file en inscrivant `COPY ./config/apache2.conf /etc/apache2/`. Ce qui permet à votre image d'être modifié de façon permanente.



# Mail

## Dossiers et fichier de configuration

### Composition des fichiers

Arborescence du dossier ./Woodytoys/public/mail:

```
./Woodytoys/public/mail
		      ├── Dockerfile
		      ├── dovecot.conf
		      └── main.cf
```

Le Dockerfile est composé comme ceci:

```
FROM ubuntu:latest

MAINTAINER Alassane Wone <a.wone@students.ephec.be>

#installation de Postfix et Dovecot
RUN apt-get update && apt-get install -y postfix dovecot-imapd dovecot-pop3d dovecot-core

#emplacement du fichier de configuration de Postfix
COPY main.cf /etc/postfix/

#emplacement du fichier de configuration de Dovecot
COPY dovecot.conf /etc/dovecot/

#package de testes
RUN apt-get install -y nmap net-tools telnet

#port SMTPS
EXPOSE 587/tcp  

#port Imap sécurisé
EXPOSE 993/tcp

RUN postfix start
RUN service dovecot start
```

Le fichier de configuration postfix est composé comme ceci:

```
# See /usr/share/postfix/main.cf.dist for a commented, more complete version

# Debian specific:  Specifying a file name will cause the first
# line of that file to be used as the name.  The Debian default
# is /etc/mailname.
#myorigin = /etc/mailname

biff = no

# appending .domain is the MUA's job.
append_dot_mydomain = no

# Uncomment the next line to generate "delayed mail" warnings
#delay_warning_time = 4h

readme_directory = no

# See http://www.postfix.org/COMPATIBILITY_README.html -- default to 3.6 on
# fresh installs.
compatibility_level = 3.6

# Define server identity
myhostname = Mail.woodytoys.test
mydomain = woodytoys.test

# Outgoing mail must use this as source address domain
myorigin = $mydomain
# Accepting local mail delivery for those destinations
mydestination = $myhostname localhost.$mydomain localhost $mydomain

smtpd_banner = $myhostname ESMTP $mail_name

# Network from which we accept smtp connexions
mynetworks = 127.0.0.0/8 [::ffff:127.0.0.0]/104 [::1]/128 10.10.0.192/28 0.0.0.0/0 
smtpd_relay_restrictions = permit_mynetworks,reject

#Log configuration
maillog_file=/var/log/postfix.log
debug_peer_level = 5

inet_protocols = all

alias_maps = hash:/etc/aliases
alias_database = hash:/etc/aliases

```

Le fichier de configuration dovecot est composé comme ceci:

```
protocols = pop3 imap

#Utilisation des utilisateurs systèmes et des shadow password
passdb {
  driver = shadow
}
userdb {
  driver = passwd
}

#Indiquer a dovecot ou sendmail stocke les mails et ou  il peut créer ses INBOX
mail_location = mbox:~/mail:INBOX=/var/mail/%u

#Pas de ssl par faciliter dans le cadre du TP
ssl=no
disable_plaintext_auth = no

#Configuration des logs : On veut un maximum d'information
log_path=/var/log/dovecot.log
auth_verbose = yes
auth_verbose_passwords = yes
auth_debug = yes
auth_debug_passwords = yes
mail_debug = yes
```

### Emplacement des fichiers

Il est à spécifier dans le **Dockerfile** l'emplacement des fichiers de configuration. Actuellement, les fichiers sont situés:

* Postfix (main.cf --> /etc/postfix/)

* Dovecot (dovecot.conf --> /etc/dovecot/)

Les fichiers de configuration indiquent l'emplacement de leur fichier de log respectifs:

* log postfix (maillog_file=/var/log/postfix.log)

* log dovecot (log_path=/var/log/dovecot.log)

Le fichier de configuration dovecot permet aussi de choisir l'emplacement de la boite mail des utilisateurs:

* mail_location = mbox:~/mail:INBOX=/var/mail/%u

Il ne faut pas oublier de modifier le fichier de zone pour correspondre au services mis en place. Dans notre cas, il faut ajouter ces lignes:

```
mail.m2-2.ephec-ti.be. A <ip public>;

m2-2.ephec-ti.be. MX 10 mail.m2-2.ephec-ti.be.
```

## Mise à jour

En cas de modification des services ou des paramètres de nos fichiers, se référer à la section Mise à jour plus haut.

## Ajout d'utilisateurs

Un moyen d'ajouter des utilisateurs à notre service mail est de créer des users dans nos conteneurs mais ce n'est pas une méthode viable car si le conteneur est redémarré, touts les users et leurs mails seront perdu. Il est possible de créer un lien avec une base de donnée pour que les mails et les adresses mails soient stockés en sécurité et sans risque de perte d'information.

(pas encore mis en place)

## Troubleshooting et erreurs possibles

### Mon conteneur se lance mais ne reste pas ouvert/considère que les services on fini de se lancer:

* utiliser la commande ```CMD /usr/sbin/postfix start && /usr/sbin/dovecot -F``` dans le Dockerfile pour lancer nos service peut suffire.

* lancer le le conteneur en utilisant la commande ```command: tail -F anything``` pour que ce dernier cherche un fichier en permanence sans le trouver,  et donc reste ouvert (peu otpimisé).

### Mes services postfix et dovecot ne se lance pas tout seuls au lancement de mon conteneur:

* Une image postfix et dovecot est disponible et optimisée pour ces cas particuliers.

* Implémenter son conteneur dans le cloud peut résoudre ce soucis qui ne se règle pas forcement en local.

### Tous semble correcte mais il n'y a pas déchange avec l'extérieur et rien de particulier dans les logs:

* s'assurer que les port vers l'extérieurs de notre réseaux virtuelle soit ouverts.Changement config:
Acces config:
Pour changer la config ou autre fichier present sur le container en cours d'execution il suffit de se connecter via le cli azure avec la commande az container exec --resource-group RG_AdminII_2TM2-2 --name internal-resolver --exec-command "/bin/sh". Cela donne acces a un shell bash dans le conteneur ce qui permet de changer les fichiers de config. Les fichiers de configs sont dans le repertoire '/etc/bind`.

Root
  └── 📂etc
       └── 📂bind
            └── 📜named.conf
            └── 📜woodytoys.lab.zone
Pour le changer de maniere persistente il faut changer la configuration en local et rebuild l'image avec docker (l'image doit etre tag CRAdminII22TM22.azurecr.io/internal/internal-resolver. Ensuite il faut push l'image avec le tag "latest" sur le container registry "CRAdminII2TM22" avec la commande docker push CRAdminII22TM22.azurecr.io/internal/internal-resolver. La configuration local est dans le git sous Woodytoys/private/resolver

Woodytoys
    └── 📂Woodytoys
         └── 📂private
              └── 📂resolver
                   └── 📜named.conf
                   └── 📜woodytoys.lab.zone
                   └── 📜Dockerfile

Organisation config
Il y a deux fichier de configuration pour le resolver. "named.conf" qui definit le fonctionnement du service bind et "woodytoys.lab.zone" qui reprend les informations de la zone woodytoys.lab. Ces deux fichiers se trouvent dans /etc/bind sur le container et dans Woodytoys/private/resolver au niveau du git.

Pour rajouter un ressource record dans la zone il suffit de l'ajouter a la fin du fichier de zone en respectant la meme mise en forme.

Ajout record
De même que la config pour changer les données dans la zone dans le conteneur il faut se connecter sur le conteneur avec la commande az container exec --resource-group RG_AdminII_2TM2-2 --name internal-soa --exec-command "/bin/sh". Il suffit ensuite de modifier le fichier de zone qui se trouve sur /etc/bind/woodytoys.lab.zone. Une fois modifier le service peut etre relancer avec named restart.

Troubleshooting
Logs
Conteneur Les logs du conteneur sont accessiblent avec la commande az container logs --resource-group RG_AdminII_2TM2-2 --name internal-x x etant soa ou resolver en fonction du conteneur.
Pour voir en direct le STDOUT et le STDERR du conteneur il est possible de stream ces outputs a son cli local grace a la commande az container attach --resource-group RG_AdminII_2TM2-2 --name internal-x x etant soa ou resolver en fonction du conteneur.

Il est aussi possible de voir la liste des evenement qu'a subit le conteneur (cad pulling, started etc) avec la commande az container show --resource-group myResourceGroup --name internal-x x etant soa ou resolver en fonction du conteneur.

Pour plus d'informations a propos de ces commandes voir [la documentation azure](https://learn.microsoft.com/en-us/azure/container-instances/container-instances-get-logs).

Bind Les logs du service bind sont accesiblent dans le repertoir  /var/log/syslog du conteneur (voir acces config pour comment s'y connecter).
Nous travaillons sur des volumes pour avoir des logs persistent au dela du cycle de vie du conteneur.

Erreurs frequentes
Pour les conteneurs azure:

[azure](https://learn.microsoft.com/en-us/azure/container-instances/container-instances-troubleshooting)

Pour le resolver:

quand le resolver ne donne pas la bonne adresse ip ca peut etre du a un changement dans le réseau.
Si le resolver ne trouve aucun ressource record pour la zone woodytoys.lab c'est possible que la zone n'ai pas été charger. Pour voir cela il faut consulter les logs qui en donneront aussi la raison. Alternativement en etant connecter sur le conteneur la commande named-checkzone woodytoys.lab.zone donnera l'erreur.
Les clients peuvent chercher sur le mauvais serveur, dans ce cas il faut indiquer l'adresse ip du resolveur dans le fichier /etc/resolv.conf du clientChangement config:
Acces config:
Pour changer la config ou autre fichier present sur le container en cours d'execution il suffit de se connecter via le cli azure avec la commande az container exec --resource-group RG_AdminII_2TM2-2 --name internal-resolver --exec-command "/bin/sh". Cela donne acces a un shell bash dans le conteneur ce qui permet de changer les fichiers de config. Les fichiers de configs sont dans le repertoire '/etc/bind`.

Root
  └── 📂etc
       └── 📂bind
            └── 📜named.conf
            └── 📜woodytoys.lab.zone
Pour le changer de maniere persistente il faut changer la configuration en local et rebuild l'image avec docker (l'image doit etre tag CRAdminII22TM22.azurecr.io/internal/internal-resolver. Ensuite il faut push l'image avec le tag "latest" sur le container registry "CRAdminII2TM22" avec la commande docker push CRAdminII22TM22.azurecr.io/internal/internal-resolver. La configuration local est dans le git sous Woodytoys/private/resolver

Woodytoys
    └── 📂Woodytoys
         └── 📂private
              └── 📂resolver
                   └── 📜named.conf
                   └── 📜woodytoys.lab.zone
                   └── 📜Dockerfile

Organisation config
Il y a deux fichier de configuration pour le resolver. "named.conf" qui definit le fonctionnement du service bind et "woodytoys.lab.zone" qui reprend les informations de la zone woodytoys.lab. Ces deux fichiers se trouvent dans /etc/bind sur le container et dans Woodytoys/private/resolver au niveau du git.

Pour rajouter un ressource record dans la zone il suffit de l'ajouter a la fin du fichier de zone en respectant la meme mise en forme.

Ajout record
De même que la config pour changer les données dans la zone dans le conteneur il faut se connecter sur le conteneur avec la commande az container exec --resource-group RG_AdminII_2TM2-2 --name internal-soa --exec-command "/bin/sh". Il suffit ensuite de modifier le fichier de zone qui se trouve sur /etc/bind/woodytoys.lab.zone. Une fois modifier le service peut etre relancer avec named restart.

Troubleshooting
Logs
Conteneur Les logs du conteneur sont accessiblent avec la commande az container logs --resource-group RG_AdminII_2TM2-2 --name internal-x x etant soa ou resolver en fonction du conteneur.
Pour voir en direct le STDOUT et le STDERR du conteneur il est possible de stream ces outputs a son cli local grace a la commande az container attach --resource-group RG_AdminII_2TM2-2 --name internal-x x etant soa ou resolver en fonction du conteneur.

Il est aussi possible de voir la liste des evenement qu'a subit le conteneur (cad pulling, started etc) avec la commande az container show --resource-group myResourceGroup --name internal-x x etant soa ou resolver en fonction du conteneur.

Pour plus d'informations a propos de ces commandes voir [la documentation azure](https://learn.microsoft.com/en-us/azure/container-instances/container-instances-get-logs).

Bind Les logs du service bind sont accesiblent dans le repertoir  /var/log/syslog du conteneur (voir acces config pour comment s'y connecter).
Nous travaillons sur des volumes pour avoir des logs persistent au dela du cycle de vie du conteneur.

Erreurs frequentes
Pour les conteneurs azure:

[azure](https://learn.microsoft.com/en-us/azure/container-instances/container-instances-troubleshooting)

Pour le resolver:

quand le resolver ne donne pas la bonne adresse ip ca peut etre du a un changement dans le réseau.
Si le resolver ne trouve aucun ressource record pour la zone woodytoys.lab c'est possible que la zone n'ai pas été charger. Pour voir cela il faut consulter les logs qui en donneront aussi la raison. Alternativement en etant connecter sur le conteneur la commande named-checkzone woodytoys.lab.zone donnera l'erreur.
Les clients peuvent chercher sur le mauvais serveur, dans ce cas il faut indiquer l'adresse ip du resolveur dans le fichier /etc/resolv.conf du clientChangement config:
Acces config:
Pour changer la config ou autre fichier present sur le container en cours d'execution il suffit de se connecter via le cli azure avec la commande az container exec --resource-group RG_AdminII_2TM2-2 --name internal-resolver --exec-command "/bin/sh". Cela donne acces a un shell bash dans le conteneur ce qui permet de changer les fichiers de config. Les fichiers de configs sont dans le repertoire '/etc/bind`.

Root
  └── 📂etc
       └── 📂bind
            └── 📜named.conf
            └── 📜woodytoys.lab.zone
Pour le changer de maniere persistente il faut changer la configuration en local et rebuild l'image avec docker (l'image doit etre tag CRAdminII22TM22.azurecr.io/internal/internal-resolver. Ensuite il faut push l'image avec le tag "latest" sur le container registry "CRAdminII2TM22" avec la commande docker push CRAdminII22TM22.azurecr.io/internal/internal-resolver. La configuration local est dans le git sous Woodytoys/private/resolver

Woodytoys
    └── 📂Woodytoys
         └── 📂private
              └── 📂resolver
                   └── 📜named.conf
                   └── 📜woodytoys.lab.zone
                   └── 📜Dockerfile

Organisation config
Il y a deux fichier de configuration pour le resolver. "named.conf" qui definit le fonctionnement du service bind et "woodytoys.lab.zone" qui reprend les informations de la zone woodytoys.lab. Ces deux fichiers se trouvent dans /etc/bind sur le container et dans Woodytoys/private/resolver au niveau du git.

Pour rajouter un ressource record dans la zone il suffit de l'ajouter a la fin du fichier de zone en respectant la meme mise en forme.

Ajout record
De même que la config pour changer les données dans la zone dans le conteneur il faut se connecter sur le conteneur avec la commande az container exec --resource-group RG_AdminII_2TM2-2 --name internal-soa --exec-command "/bin/sh". Il suffit ensuite de modifier le fichier de zone qui se trouve sur /etc/bind/woodytoys.lab.zone. Une fois modifier le service peut etre relancer avec named restart.

Troubleshooting
Logs
Conteneur Les logs du conteneur sont accessiblent avec la commande az container logs --resource-group RG_AdminII_2TM2-2 --name internal-x x etant soa ou resolver en fonction du conteneur.
Pour voir en direct le STDOUT et le STDERR du conteneur il est possible de stream ces outputs a son cli local grace a la commande az container attach --resource-group RG_AdminII_2TM2-2 --name internal-x x etant soa ou resolver en fonction du conteneur.

Il est aussi possible de voir la liste des evenement qu'a subit le conteneur (cad pulling, started etc) avec la commande az container show --resource-group myResourceGroup --name internal-x x etant soa ou resolver en fonction du conteneur.

Pour plus d'informations a propos de ces commandes voir [la documentation azure](https://learn.microsoft.com/en-us/azure/container-instances/container-instances-get-logs).

Bind Les logs du service bind sont accesiblent dans le repertoir  /var/log/syslog du conteneur (voir acces config pour comment s'y connecter).
Nous travaillons sur des volumes pour avoir des logs persistent au dela du cycle de vie du conteneur.

Erreurs frequentes
Pour les conteneurs azure:

[azure](https://learn.microsoft.com/en-us/azure/container-instances/container-instances-troubleshooting)

Pour le resolver:

quand le resolver ne donne pas la bonne adresse ip ca peut etre du a un changement dans le réseau.
Si le resolver ne trouve aucun ressource record pour la zone woodytoys.lab c'est possible que la zone n'ai pas été charger. Pour voir cela il faut consulter les logs qui en donneront aussi la raison. Alternativement en etant connecter sur le conteneur la commande named-checkzone woodytoys.lab.zone donnera l'erreur.
Les clients peuvent chercher sur le mauvais serveur, dans ce cas il faut indiquer l'adresse ip du resolveur dans le fichier /etc/resolv.conf du client