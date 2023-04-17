## Compositions de l'image de la base de données
Elle contient l'image ***mysql*** par défaut.

`FROM mysql`

`ENTRYPOINT ./databasesWoodytoys/woodytoys.sql`

Elle contient aussi un fichier par défaut pour introduire des informations de bases. Pour avoir un exemple de requête à la base de données.
On intègre aussi des variables d'environnements pour avoir un compte sécurisé en plus du compte root (administrateur) dans la base de données. Celui-ci pourra ajouter d'autres utilisateurs et gérer celle-ci.

`ALTER USER 'admin' IDENTIFIED WITH mysql_native_password BY 'admin';`

## Le contenu par défaut
https://github.com/BonheureAntoine/Admin-Systeme-2-Projet/blob/4000fb9e2fb5912391c9cde9daf54d659bf79be5/trusted/db/databasesWoodytoys/woodytoys.sql#L1-L23