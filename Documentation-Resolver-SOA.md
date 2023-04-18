Pour toute manipulation dans le cli il faut avoir installer le cli azure et s'etre connecter. Pour ce faire il suffit d'un `az login` ou dans le cas ou la machine sur laquelle vous travaillez n'as pas de navigateur `az login --use-device-code` ce qui permettra de se connecter en allant sur _windows.com/devicelogin_ sur n'importe quelle navigateur.

Si la manipulation interagit avec le container registry il faudra s'y etre connecter aussi. Pour cela il faut taper `az acr login -n CRAdminII2TM22`

## Changement config:
### Acces config:

Pour changer la config ou autre fichier present sur le container en cours d'execution il suffit de se connecter via le cli azure avec la commande `az container exec --resource-group RG_AdminII_2TM2-2 --name internal-resolver --exec-command "/bin/sh"`. Cela donne acces a un shell bash dans le conteneur ce qui permet de changer les fichiers de config. Les fichiers de configs sont dans le repertoire '/etc/bind`.

```
Root
  └── 📂etc
       └── 📂bind
            └── 📜named.conf
            └── 📜woodytoys.lab.zone
```

Pour le changer de maniere persistente il faut changer la configuration en local et rebuild l'image avec docker (l'image doit etre tag `CRAdminII22TM22.azurecr.io/internal/internal-resolver`. Ensuite il faut push l'image avec le tag "latest" sur le container registry "CRAdminII2TM22" avec la commande `docker push CRAdminII22TM22.azurecr.io/internal/internal-resolver`.
La configuration local est dans le git sous `Woodytoys/private/resolver`
```
Woodytoys
    └── 📂Woodytoys
         └── 📂private
              └── 📂resolver
                   └── 📜named.conf
                   └── 📜woodytoys.lab.zone
                   └── 📜Dockerfile

```


### Organisation config

Il y a deux fichier de configuration pour le resolver. "named.conf" qui definit le fonctionnement du service bind et "woodytoys.lab.zone" qui reprend les informations de la zone woodytoys.lab. Ces deux fichiers se trouvent dans `/etc/bind` sur le container et dans `Woodytoys/private/resolver` au niveau du git.

Pour rajouter un ressource record dans la zone il suffit de l'ajouter a la fin du fichier de zone en respectant la meme mise en forme.

### Ajout record

De même que la config pour changer les données dans la zone dans le conteneur il faut se connecter sur le conteneur avec la commande `az container exec --resource-group RG_AdminII_2TM2-2 --name internal-soa --exec-command "/bin/sh"`. Il suffit ensuite de modifier le fichier de zone qui se trouve sur `/etc/bind/woodytoys.lab.zone`. Une fois modifier le service peut etre relancer avec named `restart`.

## Troubleshooting
### Logs
1. Conteneur
Les logs du conteneur sont accessiblent avec la commande `az container logs --resource-group RG_AdminII_2TM2-2 --name internal-x` x etant soa ou resolver en fonction du conteneur.

Pour voir en direct le STDOUT et le STDERR du conteneur il est possible de stream ces outputs a son cli local grace a la commande `az container attach --resource-group RG_AdminII_2TM2-2 --name internal-x` x etant soa ou resolver en fonction du conteneur.

Il est aussi possible de voir la liste des evenement qu'a subit le conteneur (cad pulling, started etc) avec la commande `az container show --resource-group myResourceGroup --name internal-x` x etant soa ou resolver en fonction du conteneur.

Pour plus d'informations a propos de ces commandes voir [la documentation azure](https://learn.microsoft.com/en-us/azure/container-instances/container-instances-get-logs).

2. Bind
Les logs du service bind sont accesiblent dans le repertoir ` /var/log/syslog` du conteneur (voir acces config pour comment s'y connecter).

Nous travaillons sur des volumes pour avoir des logs persistent au dela du cycle de vie du conteneur.
### Erreurs frequentes
Pour les conteneurs azure:

[azure](https://learn.microsoft.com/en-us/azure/container-instances/container-instances-troubleshooting)

Pour le resolver:

* quand le resolver ne donne pas la bonne adresse ip ca peut etre du a un changement dans le réseau.
* Si le resolver ne trouve aucun ressource record pour la zone woodytoys.lab c'est possible que la zone n'ai pas été charger. Pour voir cela il faut consulter les logs qui en donneront aussi la raison. Alternativement en etant connecter sur le conteneur la commande `named-checkzone woodytoys.lab.zone` donnera l'erreur.
* Les clients peuvent chercher sur le mauvais serveur, dans ce cas il faut indiquer l'adresse ip du resolveur dans le fichier `/etc/resolv.conf` du client