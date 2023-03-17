# Schémas
## Schéma de l'ensemble du réseaux

![224798268-e3dc2b43-255e-4f85-ae60-63b634b6185e](https://user-images.githubusercontent.com/116933854/226066532-1ca4f804-9f2d-4dd0-8920-432704893a0b.png)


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

La partie Administrative est composé de la direction, le secretaria, la comptabilité et les commerciaux. Nous avons concacré le même réseaux pour tout ces corps de métiers. Si l'entreprise s'agrandit, l'évolution sera moins importante que dans la partie hangar/atelier.
Chaque partie aura un portail pour permettre l'entrée dans le cloud.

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