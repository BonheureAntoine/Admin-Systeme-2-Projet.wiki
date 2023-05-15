# Analyse de la sécurité

Au niveau des service mails, nous nous réfèrerons au critères CIA (Confidentialité, Intégrité, Disponibilité ou _Availablility_ en anglais) pour s'assurer de la sécurité de notre infrastructure. Nous nous assurerons que chaque biens aura au moins une solution de sécurité et qu'elle(s) est(sont) cohérente(s).

## Biens à protéger

### Le contenu du mail:

Menaces sur la confidentialité et l'intégrité.

Le contenu du mail peut être altéré ou récupérer si des personnes non-autorisées on accès à l'infrastructure. C'est possible si le service mail est en open relay ou si le DNS et reverse DNS sont mal configuré.

**solution**: chiffrement, signature DKIM

### L'accès aux services:

Menaces sur l'intégrité et la disponibilité.

Comme mentionné plus haut, l'accès aux services est un point plutôt sensible dans la sécurité des services mail. Ces potentiels problèmes sont évitables en mettant en place une gestion du trafic et en évitant l'open relay.

**solution**: pas en open relay, bonne configuration du DNS et de postfix et dovecot

### Le trafic autorisé:

Menaces sur la disponibilité.

S'assurer que les informations qui transitent dans notre infrastructure soient d'origines connues est aussi très important. Sans ces précautions, il y a des risques que la société se fasse volée des données importantes ou que des virus infectent le réseau.

**solution**: anti-spam, Reverse DNS bien configuré, whitelist des IPs autorisées

## Tableau récapitulatif

<table>
<tr><td><b>Menace</b></td> <td><b>Probabilité</b></td> <td><b>Impact</b></td> <td><b>Estimation du risque</b></td> <td><b>Contre-mesure</b></td> </tr>
<tr><td>Spam/phishing</td> <td>Forte</td> <td>Moyen</td> <td>Important</td> <td>anti-spam</td> </tr>
<tr><td>Déni de service (<i>(D)</i>-DoS)</td> <td>Moyenne</td> <td>Moyen</td> <td>Important</td> <td>Gérer le trafic autorisé</td> </tr>
<tr><td>vol de données</td> <td>Moyenne</td> <td>Fort</td> <td>Elevé</td> <td>Chiffrer les mails</td> </tr>
<tr><td>Usurpation de compte</td> <td>Faible</td> <td>Fort</td> <td>Important</td> <td>Créer une whitelist d'IPs</td> </tr>
<tr><td>Alteration de mails interceptés</td> <td>Très faible</td> <td>Fort</td> <td>Faible</td> <td>Mise en place de DKIM</td> </tr>
</table>

## risques résiduels

### perte des mails:

la mise en place de comptes et de mailbox dans la base de données permet d'éviter leur perte si les services venaient à se couper à cause de DDoS ou simplement d'un crash server (ou autre). 