## Nouveau dev:

En cas d'un nouveau dev travaillant sur le projet il faut commencer par le rajouter dans l'active directory azure (dans le cadre de ce projet nous sommes sur celui de l'ephec et n'y avons donc pas accès). Une fois dans l'AD il faut lui donner acces au ressource necessaire. Cela peut etre fait facilement a travers le portail azure. Une fois sur le portail azure, il faut naviguer sur le ressource groupe. Dans l'onglet access control on ajoute un "role assignment" (concretement le bouton ajouter). Il faut ensuite selectionner le membre dans l'active directory et lui donner les roles necessaires. (voir [Azure RBAC](https://learn.microsoft.com/en-us/azure/role-based-access-control/) pour plus de détail).

## Mise a jour

Pour mettre a jour des services dans les conteneurs il faut mettre a jour ce qu'il faut en local et rebuild l'image du conteneur. Une fois rebuild et tag correctement (à savoir `<cradminii2tm22.azurecr.io/<nom du conteneur>:latest`) il faut faire `docker push <tag de l'image>`. Il suffit ensuite de restart le conteneur dans le portail et il reprendra la nouvelle image comme base.