# Analyse service Web
## Besoins techniques
_"La vente des produits s’effectue uniquement en B2B (revendeurs). L’entreprise dispose d’un portail Web public présentant ses produits (www.woodytoys.be), d’un site de vente en ligne réservé aux revendeurs (b2b.woodytoys.be), et d’un site de gestion interne (ERP). Le code source de ces trois sites est préexistant, il s’agit d’un site statique en HTML/CSS pour le site vitrine, et de sites dynamiques en PHP/MySQL pour le site b2b et l’intranet. Ces deux derniers sont alimentés par une base de données commune."_
* Un serveur web qui hébergera un site vitrine pour la présentation de l'entreprise "_**Woodytoys**_" et des produits de celle-ci.
* Un server web qui hébergera un site de vente en ligne réservé aux revendeurs et un site de gestion interne.
* Une base de données en MySQL.
## Choix du logiciel
### Descriptions des solutions possibles [[1](https://github.com/BonheureAntoine/Admin-Systeme-2-Projet/wiki/Analyse-Service-Web/_edit#bibliographie),[2](https://github.com/BonheureAntoine/Admin-Systeme-2-Projet/wiki/Analyse-Service-Web/_edit#bibliographie),[3](https://github.com/BonheureAntoine/Admin-Systeme-2-Projet/wiki/Analyse-Service-Web/_edit#bibliographie),[4](https://github.com/BonheureAntoine/Admin-Systeme-2-Projet/wiki/Analyse-Service-Web/_edit#bibliographie),[5](https://github.com/BonheureAntoine/Admin-Systeme-2-Projet/wiki/Analyse-Service-Web/_edit#bibliographie),[6](https://github.com/BonheureAntoine/Admin-Systeme-2-Projet/wiki/Analyse-Service-Web/_edit#bibliographie)]
* [Apache](https://httpd.apache.org/) : Basé sur une architecture orientée sur les **processus**. L'objectif d'Apache est de fournir un serveur sécurisé et efficace. Il est extensible et fournit des service HTTP avec les normes courantes. Il est le plus populaire des serveurs web utilisés.
> * Avantage: Hébergement mutualisé
> * Inconvénient: Consommation élevé de mémoire serveur
* [Nginx](https://docs.nginx.com/): Basé sur un algorithme de traitement qui repose sur les **événements**. L'objectif d'Nginx est de fournir un serveur web sécurisé à haute performance. Il est le deuxième serveur web le plus utilisé.
> * Avantage: Traitement élevé pour un très gros trafic.
> * Inconvénient: Ne peut pas servir du contenu dynamique sans extension. 
* [Lighttpd](https://redmine.lighttpd.net/projects/lighttpd/wiki#Description): Basé sur le technologie C ( des sockets pour générer les connexions réseaux). L'objectif de lighttpd est d'offrir un serveur web optimisé pour les environnements à haute vitesse tout en restant sécuriser et flexible.
> * Avantage: Web sécurisé, rapide, conforme et très flexible. Il est un très bon serveur pour les sites à très haute perfomances.
> * Inconvénient: Plus difficile à configurer qu'apache et nginx à cause de peu de modules ajoutable.

### Comparaison
Logiciels| Opensource | Documentation | vitesse site static | vitesse site dynamic | traitement contenu dynamic (natif) | ssl ?
-- | -- | -- | -- | -- | -- | --
Apache | V | Très documenté |10770 req/s | 108 req/s  | V | V
Nginx | V | Documenté |20232 req/s  | 108 req/s  | X | V 
Lighttpd | V | Peu documenté |V|V|V|  V 

Logiciel|Apache|Nginx|Lighttpd
--|--|--|--
Opensource|V|V|V
Documentation|Très documenté | Documenté |Peu documenté
Vitesse site statique| 10770 req/s |20232 req/s  | V
Vitesse site dynamique|  108 req/s  | 108 req/s  |V
SSL | V |V|V
traitement contenu dynamic (natif)| V | X (Externalise le traitement du contenu dynamique)| V

### Choix et justification
Nous allons utiliser Apache. C'est un serveur Web qui permet un déploiement de sites statiques et de sites dynamiques.
Contrairement à Nginx qui lui permet un déploiement de sites statiques mais au niveau dynamique, il a besoin d'une extension.
Lighttpd est trop peu documenter et plus difficile à configurer. Il y a tres peu de module sur ce service et ce serait beaucoup trop complexe à configurer pour l'ensemble du projet.

Comme les sites B2B et interne sont ne PHP/MySQL. Apache sera beaucoup plus facile à configurer que Nginx car il ne sait pas gérer seul ce type de sites.

Les serveurs Apache sont modulable, donc plus flexible et peuvent s'adapter plus efficacement lors d'une personnalisation du serveur. 

## Bibliographie
[1] Roua K , Mar 09, 2023, NGINX vs Apache – Choisir le Meilleur Serveur Web en 2023,
https://www.hostinger.fr/tutoriels/apache-vs-nginx

[2] Jacques Tremblay, Mis à jours 5 mai 2020, Comparatif Apache vs Nginx: Lequel est meilleur ?,
https://www.tophebergeur.com/blog/comparatif-apache-vs-nginx/#:%7E:text=La%20principale%20diff%C3%A9rence%20entre%20Apache,requ%C3%AAtes%20pour%20un%20seul%20thread

[3] Wikipédia, This page was last edited on 10 February 2023, at 21:26 (UTC), Comparison of web server software https://en.wikipedia.org/wiki/Comparison_of_web_server_software

[4] Kavya Bali
, September 7 2022, Apache Vs NGINX – Which Is The Best Web Server for You?, https://serverguy.com/comparison/apache-vs-nginx/#:%7E:text=The%20main%20difference%20between%20Apache,multiple%20requests%20within%20one%20thre

[5] John Otieno, 2022, Setup SSL Lighttpd,https://linuxhint.com/setup-ssl-lighttpd/

[6] Mis à jour par gstrauss, 10 février 2023, Welcome to Lighttpd, https://redmine.lighttpd.net/projects/lighttpd/wiki#Description

[7]Kinta, Dernière mise à jour : 11 février 2022, Qu’est-ce que Nginx ? Qu’est-ce que c’est et comment ça marche
https://kinsta.com/fr/base-de-connaissances/qu-est-ce-que-nginx/
