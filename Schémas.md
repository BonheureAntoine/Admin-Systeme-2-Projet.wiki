# Schémas
## Schéma de l'ensemble du réseaux

![image](https://user-images.githubusercontent.com/114523210/226751974-3918cbd8-67e4-48db-9168-e945d3344ca1.png)


## Description du schéma de l'ensemble du réseaux
Notre schéma est divisé en 2 parties:
 - La zone de l'entreprise des éléments physique et elle est divisé en 2:
	>* Partie Hangar/Atelier qui est dans un batiment
	>* Partie Administrative qui est dans un autre batiment
 - La zone du cloud qui est composé d'éléments logiques et elle est divisé en 3 :
	>* Trusted zone : zone protégé ou sera mis les élements interne à l'entreprise
	>* DMZ (demilitarized zone): zone ouvert au public
	>* Database zone: zone où toutes les databases seront reprises

### La zone de l'entreprise

La partie Hangar/Atelier est grande et peut avoir beaucoup de éléments qui ont besoin d'une ip donc nous avons concacré un réseaux pour une grande partie. S'il faut agrandir le réseaux, il sera pret à acceuillir d'autre appareil.

La partie Administrative est composé de la direction, le secrétariat, la comptabilité et les commerciaux. Nous avons consacré des sous-réseaux pour chacun avec un nombre supplémentaire d'adresses pour un futur agrandissement de l'entreprise.

### La zone du cloud
La Trusted zone qui sera la zone la plus protégé de l'entreprise.

Elle conteindra un serveur web pour le site interne de l'entreprise qui tournera dynamiquement en php/mysql.

Elle conteindra aussi un SOA et un resolver pour tout ce qui sera interne à l'entreprise. Il y aura une protection logique des élements entre le privé et le publique.

### La Database zone 
La Database zone est la zone où toutes les base de données seront reprises. Elle offre une sécurité à la Trusted zone. Les demandes de données de la Trusted zone et de la DMZ seront séparés.

### La DMZ est la zone publique dis la moins sécurisé. 
Elle contiendra un serveur web qui sera pour le site vitrine(site statique) et pour le site B2B (site dynamique). Donc il tournera pour les deux sites.

Elle conteindra une serveur mail pour les mails.

Elle contiendra un SOA et un résolveur pour les éléments extérieur à l'entreprise.


Il y a un firewall mis entre l'internet et la partie cloud. Il est la pour représenter la protection/le filtrage qu'on éffectue en entrant dans le site.

### En conclusion,
Les parties sont bien définis mais il reste encore une réflexion sur le firewall/ la protection qu'on éffectuera sur les différentes parties.

## Schéma de conteneurisation

![image](https://user-images.githubusercontent.com/116933854/226751167-b78c930e-1f39-46ae-bb3b-73ab47151c63.png)
![conteneurisation](https://user-images.githubusercontent.com/116933854/226753148-7ef39aa7-cf48-43c1-8d3b-4a0adc718158.svg)

Le reseau de conteneurisation se base sur le driver ipvlan configurer en mode L3. Chaque subnet representer sur le schéma communique entre eux a travers l'eth0 qui fait comme un routeur L3. C'est aussi a travers ce "routeur" que la dmz a acces a l'internet. Elle permet donc aussi de gerer le traffic entrant comme un firewall.