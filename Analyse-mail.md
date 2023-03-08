# Analyse mail

## Identification dans le cahier des charges des fonctionnalités et demandes liée au service

L’entreprise souhaite:

- fournir une adresse mail à chacun de ses employés, au format nom.prenom@woodytoys.be.

- garder ses adresses mail génériques:

     - contact@woodytoys.be, redirigée chez la secrétaire
     - b2b@woodytoys.be, redirigée sur les commerciaux

-  pouvoir consulter leur courrier électronique et en envoyer à l’aide d’un client mail classique (lourd) depuis les postes de l’entreprise 
mais aussi en déplacement ou à domicile.


## Identification des besoins techniques découlant de l'étape précédente

3 protocoles seront utilisés pour le bon fonctionnement du service:

- SMTP, envoi des mails
- POP3/IMAP, acheminement des mails
- POP3/IMAP, Récupération des mails par le destinataire 

## Identification des choix architecturaux à poser :

### Discussion des alternatives possibles

SMTP:

- Axigen

     - Pour:
    
         - fonctionnalités de collaboration 

         - supporte SMTP, IMAP et POP3

         - contient un antivirus et un Antispam

     - contre:

         - L'option gratuite ne permet que 5 utilisateurs

         - L'option payante coute plus de 400€

- Postfix

     - Pour:
    
         - très utilisé

         - gratuit

         - protection contre spybots et malwares

         - compatible avec beaucoup de POP3/IMAP différents

     - contre:

         - peut poser des soucis si trafic élevé

         - peut poser des soucis performance

         - protocole SMTP uniquement

_Postfix sera la solution utilisée_

POP3/IMAP: 

- dovecot

     - Pour:
    
         - très utilisé

         - gratuit

         - open source

         - axé sur la sécurité

         - léger

         - rapide 

         - facile à mettre en place

     - contre:

         - protocole POP3/IMAP uniquement

- courier

     - Pour:
    
         - permet le transfert entre LAN interne et internet

         - open source

         - gratuit

     - contre:

         - peut de documentation

         - peu d'utilisateurs

_Dovecot sera la solution utilisée_

### Justification du choix posé

Les mots d'ordre de nos choix ont surtout été facilité d'implémentation et gratuité.

Nos choix se sont porté sur postfix pour le protocole SMTP et Dovecot pour les protocoles POP3 et IMAP. Ces deux servers software sont gratuit, open source, relativement simple à implémenter et surtout très utilisé. La documentation sera donc plus facile d'accès.

### Traduction du choix d'architecture en schéma réseau

![Schéma mail V2](https://user-images.githubusercontent.com/93404848/223738446-1002e949-dbf5-45c5-97a2-7dc0f0fd7a41.png)

## Choix des solutions logicielles

### Détermination des critères de choix en regard de la demande du client



### Identification des solutions possibles



### Classification des solutions identifiées en regard des critères, sur base d'éléments factuels référencés



### Présentation du choix et justification de la solution sélectionnée



## Synthèse de la solution finale et de son architecture : Description de l'ensemble et identification des éléments importants de la configuration



## Sources

Serveurs de messagerie: https://doc.ubuntu-fr.org/serveurs_messagerie#:~:text=L%27installation%20d%27un%20serveur,ou%20IMAP%20pour%20la%20réception.

Créer un serveur de courriel: https://doc.ubuntu-fr.org/serveur_mail_avec_postfix_et_courier-imap

List of mail server software: https://en.wikipedia.org/wiki/List_of_mail_server_software

Axigen: https://en.wikipedia.org/wiki/Axigen

Postfix (software): https://en.wikipedia.org/wiki/Postfix_(software)

Courier Mail Server: https://en.wikipedia.org/wiki/Courier_Mail_Server

Dovecot: https://en.wikipedia.org/wiki/Dovecot_(software)
                      
***

_Fait par Alassane Wone_