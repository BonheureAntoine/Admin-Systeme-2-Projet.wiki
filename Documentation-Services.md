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

## Fichier de configuration

### named.conf
* Resolver/SOA interne
* SOA externe

### .zone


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

Ce qui donnera  => [nomdedomaine].l2-5.ephec-ti.be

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


