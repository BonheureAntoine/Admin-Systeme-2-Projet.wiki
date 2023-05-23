# Bien à protéger
* Résolver interne
* SOA interne
* SOA externe
* Réputation de l'entreprise
# Vulnérabilité/menace
## Intégrité

Il est important de garantir l'intégriter des réponses DNS pour empêcher tout type de pharming ou de phishing. Le pharming permet de montrer des pubs au client du dns afin de génerer de l'argent pour l'attacker. Le phishing lui renvoie à une ressource différente que celle prévu. Le pharming nuit à l'image de l'entreprise et le phishing permet aux attaquant de récupérer des données sensibles telle que des mots de passe.

Ces attaques peuvent être réaliser de plusieurs façon:

### MITM (Man In The Middle)
Une attaque MITM consiste à se mettre entre le client et le vrai serveur dns pour rediriger les requêtes et réponses dans leur conversation IP. Elle se passe de la façon suivante : 

L'attaquant crée un faux réseau, par exemple un wifi publique sans authentification avec le nom d'une enceinte. Cela lui permet d'écouter les conversations IP de tout les client qui s'y connecte. Il peut ensuite changer des informations dans la table ARP pour renvoyer les requêtes vers le serveur dns sur son propre serveur et de la même façon rediriger les réponses du serveur dns. Les informations renvoyer par le serveur dns de l'attaquant peuvent être ceux qu'il veut et cela lui permet de renvoyer le client vers son propre site web.

### Cache poisoning/Spoofing
Une attaque d'enpoisonnement de cache aussi appeler spoofing consiste à changer les informations présente dans le cache d'un serveur dns. En effet, les serveurs dns mettent les réponses qu'elles reçoivent de la part d'un SOA dans leur cache pendant un temps dicter par la configuration TTL du SOA. Pour empoisonner ce cache l'attaquant se met dans le rôle d'un client du serveur dns afin de génerer un requête vers le SOA. Il fait ensuit guise de SOA et répond à la requête du serveur dns pour lui donner l'adresse d'un site malveillant en lieu de l'adresse du vrai site.

### Tunneling

Le DNS tunneling est une technique qui permet de faire passer des petites quantités de données à travers un firewall en les cachants dans des échanges DNS. Ces petites quantités de données peuvent être par exemple des petites commandes insérer dans des réponses qui permettent de contrôler la machine destinataire ou dans l'autre sens des informations confidentiels insérer dans des requêtes pour les sortirs d'un réseau sécuriser.

## Disponibilité

* (Distributed) Denial of service

L'attaque DDOS ou attaque de déni de service distribué est une attaque qui vise a rendre un service inaccessible en l'inondant de requête.  Le terme distribué vient du fait que ces attaques proviennent d'un réseau de machine "zombie" toute controlé par un même attaquant. Cela rend la tache de bloquer ces attaquers plus difficile en empechant de tout simplement bloquer l'adresse ip d'où provient l'attaque.

# Contre mesures

## DNSSec

# Résumer

Menace | Probabilité | Impact | Estimation du risque | Contre-mesure
-- | -- | -- | -- | --
Cache poisoning | Forte | Important| | dnssec
Tunneling | Moyen | Fort | Important | dnssec
MITM | Forte | Fort | Important | dnssec
DDOS | Forte | Fort | Important | dnssec


# Source 

Security, P. (2022) Qu’est-ce qu’une attaque man-in-the-middle (MITM) ?, Panda Security Mediacenter. Available at: https://www.pandasecurity.com/fr/mediacenter/securite/attaque-man-in-the-middle/ (Accessed: 14 May 2023). 

ITGSADM itgs-solutions (2020) Qu’est-ce que l’usurpation de nom de domaine (DNS), itgs-solutions. Available at: https://blog.itgs-solutions.ch/quest-ce-que-lusurpation-de-nom-de-domaine-dns/ (Accessed: 14 May 2023). 

What is DNS cache poisoning? | DNS spoofing | cloudflare (no date) cloudflare. Available at: https://www.cloudflare.com/learning/dns/dns-cache-poisoning/ (Accessed: 14 May 2023). 

What is DNS tunneling?. Palo Alto Networks. (n.d.). https://www.paloaltonetworks.com/cyberpedia/what-is-dns-tunneling 