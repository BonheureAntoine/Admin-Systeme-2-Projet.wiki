# Contenu du conteneur
## L'images
L'image initial est `php:8.0-apache`.

On y ajoute les extensions mysql et mysqli.
`RUN docker-php-ext-install mysqli pdo pdo_mysql && docker-php-ext-enable mysqli`

On modifie la page par défaut pour avoir la page PHP en premier. En lui ajoutant aussi la page php dans ces dossiers de bases (/var/www/).
```
RUN mkdir /var/log/apache2/php
COPY ./config/intranet.conf /etc/apache2/sites-available/
COPY ./sites/ /var/www/

RUN a2dissite 000-default.conf
RUN a2ensite intranet.conf
```
# Guide de maintenance
Pour toute manipulation dans le cli il faut avoir installer le cli azure et s'etre connecter. Pour ce faire il suffit d'un `az login` ou dans le cas ou la machine sur laquelle vous travaillez n'as pas de navigateur `az login --use-device-code` ce qui permettra de se connecter en allant sur windows.com/devicelogin sur n'importe quelle navigateur.

Si la manipulation interagit avec le container registry il faudra s'y etre connecter aussi. Pour cela il faut taper `az acr login -n CRAdminII2TM22`.
##
