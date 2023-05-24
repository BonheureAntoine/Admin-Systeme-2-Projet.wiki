# Analyse de la sécurité

## Risques et vulnérabilités

**1. Attaques DOS ou DDOS (Denial Of Service Attack ou Distributed Denial of Service attack) :**

  Il en existe plusieurs sortes :

   1.1 La surcharge de la structure des documents

  `Elle s'effectue en créant une arborescence infinie ou en créant des valeurs incorrectes.`

   1.2 La surcharge de la taille du document

  `Elle s'effectue en provoquant une consommation de mémoire trop importante.`

   1.3 La replay attack (La plus connue)

  ```
  Elle s'effectue à l'aide d'envoi de requêtes à répétition dans de petits intervalles de temps ce qui peut mener à une surcharge du service

     1.3.1 Lorsque l'attaque survient d'une seule machine elle s'appelle DOS

     1.3.2 Lorsque l'attaque survient, de nombreuses machines dites "zombies" on l'appel DDOS
  ```

**2. SQL Injections :**

C'est une attaque visant à s'approprier les codes du site web d'une victime. Le but étant d'injecter une version modifiée du code SQL dans le flux de données de la cible. Ils n'ont pas accès directement à la base de données cependant ils peuvent faire des requêtes sur le serveur web et ce serveur va donc faire des requêtes à la base de données ce qui leur permet de récupérer , altérer... la base de données sans besoin de connexion dessus.

**3. Contrôle d'accès cassé :**

Le contrôle d'accès sert à gérer l'accès à certains contenus en fonction de l'utilité. Si il n'est pas mis en place, cela peut entrainer des failles de sécurité que les attaquants pourraient exploiter.

**4. Vol des sessions :**

C'est une attaque visant à écouter un échange entre un client et un fournisseur, si cet échange n'est pas crypté il est possible d'usurper l'identité du client ou vole les informations envoyées et reçues.

**5. Cross Site Request Forgery :**

L'attaque vise à faire en sorte que le navigateur de l'utilisateur envoie des requêtes modifiées au site cible avec les cookies ou identifiants de l'utilisateur ce qui permettrai de changer des éléments du site avec les permissions de l'utilisateur.

**6. HTTPS non configurer:**

Le protocole HTTP envoie les données en clair sur le réseau, et donc n'importe quel dispositif entre l'utilisateur et le serveur web peut voir les requêtes qui y sont envoyées et les modifier. Il est donc important de le configurer.

**7. Mauvaise Configuration Database :**

Comme son nom l'indique une mauvaise configuration de database est une porte ouverte à énormément d'attaque. Lors de la configuration il faut faire attention au point suivant :

  7.1 Database exposée :

 ```
 Si la Database est disponible directement depuis le réseau externe (exemple le port 3306 est ouvert), une personne malintentionnée aura une plus grande 
 surface d'attaque, et ce sera donc plus compliqué pour nous d'assurer la sécurité d'une base de données.
 ```
  7.2 L'Utilisateur root sur la Database:

 ```
 Si un pirate arrive à avoir accès avec la DB et que l'utilisateur root n'est pas correctement configurer , pire possède les paramètres par  
 défaut(facilement trouvable en ligne), il aura accès aux permissions de l'administrateur de la DB qu'un site utilise et donc faire ce qu'il 
 désire de la database. Il est important de noté que tout les utilisateurs doivent être correctement configurer car toute utilisateur pouvant agir 
 sur la database est une porte ouverte sur celle-ci.
```
  7.3 Stockage des credentials :

 ```
 Si les données de notre base de données venaient à être compromises, l'attaquant aura accès aux mots de passe stockés des utilisateurs.
 Il est donc important d'au minimum hasher les passwords afin que si visible ils sont , ils ne soient pas compréhensible.
 ```
**8. Mauvaises configurations de sécurité :**

 Lorsque riens n'est mis en œuvre les configurations sont faites conservés par défaut .Une configuration par défaut est faible et facilement exploitable car toute les informations sont connue.

  8.1 Exemple de mauvaise configuration:
 
```
  8.1.1 Débogage activé.

  8.1.2 Autorisations de dossier incorrectes.

  8.1.3Utilisation de comptes ou de mots de passe par défaut.

  8.1.4 Pages de configuration / configuration activées.
```
## Solution possible

1. Mettre en place un échange crypté entre client et web service (HTTPS).

2. Désactiver le support HTTP TRACE (HTPP requests/responses) sur les serveurs web et supprimer la prise en charge de HTTP TRACE sur les serveurs web.

3. Mise en place d'un mécanisme de contrôle d'accès correcte.

4. Mettre les informations dans un flux de données empêchant les pirates de contourner la sécurité.

5. Mettre à jour régulièrement le logiciel

6. Configurer correctement le serveur et la database.

7. Mise en place d'un serveur miroir qui prendrais le relais si un attaque rendais le serveur inaccessible.

8. Mise en place d'un serveur tampon qui filtrerais les entrées afin de différentié un client humain d'un zombie.

## Solution mise en place

1. Mise en place de l' https

Le HTTPS a pour but d'empêcher l'interception de communications entre notre site et nos utilisateurs. Afin que la lecture des échanges soit impossible et que les données interceptés ne peuvent être utilisé de façon malveillante. 

Le HTTPS est indispensable. Il est une barrière très efficace mais pour plus d'efficacité, il faut regénérer un certificat assez régulièrement pour un sécurité plus accru. Le certificat active le "HTTPS" afin d'assurer une connexion sécurisé entre le server web et le navigateur.

Pour ce faire, on a utilisé un site qui est un gestionnaire de certificats et un vérificateur du domaine utilisé. Le certificat a été mis en place pour le domaine "m2-2.ephec-ti.be" mais attention pas pour ces sous-domaine qui est le b2b et le www. Donc la connexion se fait en https mais on voit bien qu'elle est non sécurisé pour les sous-domaines.

Tout d'abord on doit vérifier le domaine "m2-é.ephec-ti.be" pour se faire on a utilisé la vérification par DNS. Dans le fichier de zone du SOA public il faut rajouter une ligne spécifique a la confirmation. ( Les numéros change à chaque demande de confirmation)

```
<numéro spécifique a la confirmation> 3600 IN CNAME <numéro spécifique à la confirmation>
```

Ensuite dès que la confirmation est effectué, il faut télécharger les fichiers qui sont des certificat authentification et des clés privées. Il faut les copier dans l'image pour qu'elles soit accessible pour le virtual hosting.

Ces fichiers se trouve dans un dossier à part pour par les rendre public. Exemple ne pas les mettre à la vue de tous sur github.

Dans le docker file:
```
# Copier les fichiers dans l'images
COPY ./ssl/www/ca_bundle.crt /etc/ssl/ca_bundle.crt
COPY ./ssl/www/certificate.crt /etc/ssl/certificate.crt
COPY ./ssl/www/private.key /etc/ssl/private.key

# Initialiser le ssl dans l'image
RUN a2enmod ssl
```

Enfin dans le Virtual host de chacun des sous-domaines (b2b et www), il faut ajouter les certificats. 

```
SSLEngine on
SSLCertificateFile       /etc/ssl/certificate.crt
SSLCertificateKeyFile    /etc/ssl/private.key
SSLCertificateChainFile  /etc/ssl/ca_bundle.crt
```
2. Isolation de la base de données

La base de données se trouve dans un autre sous-réseaux que la DMZ et la Trusted zone ce qui permet une plus grande sécurité du réseau.

Pour encore plus isoler la base de données nous avons créé des variables d'environnements pour que les mots de passes sensibles ne sont pas à la vue de tous. Ces mots de passe sont accessibles aux personnes qui pont la permission sur le cloud.

![image](https://github.com/BonheureAntoine/Admin-Systeme-2-Projet/assets/114523210/62fb5914-25c8-4d47-b9cc-a837477b7163)

De plus les permissions donner au niveau du site sont des permissions spécifiques aux demandes. Exemples ici au dessus on peut voir des variables d'environnements pour un lecture de la base de données et non une modification. 

3. Mise en place du Firewall sur le cloud

La mise en place du Firewall sur le cloud est un ajout de sécurité pour l'accès au site web. Seul les ports spécifique sont ouverts donc ici le 443 pour la communication entre le serveur web et les clients.




