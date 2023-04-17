Changement config:

Pour changer la config ou autre fichier present sur le container en cours d'execution il suffit de se connecter via le cli azure avec la commande `az container exec --resource-group RG_AdminII_2TM2-2 --name internal-resolver --exec-command "/bin/sh"`. Les fichiers de config sont dans le repertoire '/etc/bind`. 