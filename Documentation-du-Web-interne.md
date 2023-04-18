# Contenu du conteneur
## Description du dockerfile ayant créé le containeur
L'image initial est `php:8.0-apache`.

On y ajoute les extensions mysql et mysqli.
`RUN docker-php-ext-install mysqli pdo pdo_mysql && docker-php-ext-enable mysqli`

On modifie la page par défaut pour avoir la page PHP en premier sur le port 80. En lui ajoutant aussi la page php dans ces dossiers de bases (/var/www/). On lui ajoute aussi la configuration de cette page.
```
RUN mkdir /var/log/apache2/php
COPY ./config/intranet.conf /etc/apache2/sites-available/
COPY ./sites/ /var/www/

RUN a2dissite 000-default.conf
RUN a2ensite intranet.conf
```
# Guide de maintenance
Pour toute manipulation dans le cli il faut avoir installer le cli azure et s'être connecter. Pour ce faire il suffit d'un `az login` ou dans le cas ou la machine sur laquelle vous travaillez n'as pas de navigateur `az login --use-device-code` ce qui permettra de se connecter en allant sur windows.com/devicelogin sur n'importe quelle navigateur.

Si la manipulation interagit avec le container registry il faudra s'y être connecter aussi. Pour cela il faut taper `az acr login -n CRAdminII2TM22`.
## Configuration
Pour changer la configuration du serveur web, 
Il y a plusieurs possibilités de changement de configuration :
- Il est possible de modifier les fichiers dans le dossier `/etc/apache2` du server. (Ceci modifie les configurations du server apache)
- Il est possible de modifier les fichiers et les dossiers dans le dossier `/var/www` du server. (Ceci modifie les configurations des pages qui se trouvent dans le server).

### Modification des configurations du server apache
- copier les configurations des sites dans `/etc/apache2/sites-available`.

Le dossier de base dans le server:
```
/etc/apache2/sites-available
                            ├── 📜intranet.conf (configuration de ma page PHP)
                            ├── 📜000-default.conf (configuration de la page par défaut)
                            └── 📜default-ssl.conf (configuration de la sécurité de la page par défaut)
```


### Modifications des configurations des pages
- copier les dossiers des pages avec les pages dans `/var/www`.

Le dossier de base dans le server:
```
/var/www
        ├── 📂html
        └── 📂php
             └── 📜index.php (Page PHP)
```

Pour tout ajout, suppression et modification de pages persistant, il faudra rebuilt l'images du conteneur, la renomer et la push dans le cloud . Il faudra restart le conteneur.
Pour rebuilt l'image, voici un exemple de Dockerfile:
```
# L'image initiale
FROM php:8.0-apache

# Installation des extensions de mysql et msqli dans mon image
RUN docker-php-ext-install mysqli pdo pdo_mysql && docker-php-ext-enable mysqli

# Ajout des fichiers de configurations et des pages dans l'image
RUN mkdir /var/log/apache2/php
COPY ./config/intranet.conf /etc/apache2/sites-available/
COPY ./sites/ /var/www/

# Retirer la page par défaut et initialiser la page PHP
RUN a2dissite 000-default.conf
RUN a2ensite intranet.conf
```
