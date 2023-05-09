# Analyse de la sécurité

## Risques et vulnérabilités

1. Attaques DOS ou DDOS (Denial Of Service Attack ou Distributed Denial of Service attack) :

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

2. SQL Injections :

C'est une attaque visant à s'approprier les codes du site web d'une victime. Le but étant d'injecter une version modifiée du code SQL dans le flux de données de la cible. Ils n'ont pas accès directement à la base de données cependant ils peuvent faire des requêtes sur le serveur web et ce serveur va donc faire des requêtes à la base de données ce qui leur permet de récupérer , altérer... la base de données sans besoin de connexion dessus.

3. Contrôle d'accès cassé :

Le contrôle d'accès sert à gérer l'accès à certains contenus en fonction de l'utilité. Si il n'est pas mis en place, cela peut entrainer des failles de sécurité que les attaquants pourraient exploiter.

4. Vol des sessions :

C'est une attaque visant à écouter un échange entre un client et un fournisseur, si cet échange n'est pas crypté il est possible d'usurper l'identité du client ou vole les informations envoyées et reçues.

5. Cross Site Request Forgery :

L'attaque vise à faire en sorte que le navigateur de l'utilisateur envoie des requêtes modifiées au site cible avec les cookies ou identifiants de l'utilisateur ce qui permettrai de changer des éléments du site avec les permissions de l'utilisateur.

6. HTTPS non configurer:

Le protocole HTTP envoie les données en clair sur le réseau, et donc n'importe quel dispositif entre l'utilisateur et le serveur web peut voir les requêtes qui y sont envoyées et les modifier. Il est donc important de le configurer.

## Solution possible

## Solution mise en place