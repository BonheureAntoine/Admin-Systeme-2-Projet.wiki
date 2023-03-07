# Identification des besoins

* Héberger en ligne ses services informatiques
* Accéder sécurement à distance à ses containers
* Avoir un système facile à migrer
# Identification des choix architecturaux à poser :
## Discussion des alternatives possibles
## VPS:

Une VPS entend de mettre en place soi meme l'infrastucture logiciel au niveau de la machine virtuel, cela entend aussi le maintien de cette infrastructure et de l'aspect sécurité interne.

Ceci permet évidemment aussi un plus grand niveau de controle sur l'infrastructure. Le fait que cela se repose sur une machine virtuel veux aussi dire que cela reste facile de remigrer les systemes a une machine sur site.

## CaaS:

Les CaaS ou container as a service sont des containers héberger sur cloud mise a disposition par un fournisseur. Celui ci prend donc en charge la mise en place ainsi que la gestion de l'infrastructure (serveur, réseau, stockage et orchestration). Le fournisseur prend aussi en charge le maintient de la sécurité et les patchs.

## Justification du choix posé

Les CaaS avec un réseau virtuel est le choix posé. 
## Traduction du choix d'architecture en schéma réseau
# Choix des solutions d'hébergement
## Détermination des critères de choix en regard des besoins'
* suporte docker
* permet une connection sécurisée à distance
* permet une gestion des réseaux
* prix
* green
* BONUS : gratuit pour etudiant

## Identification des solutions possibles
* Azure Container Instances
* Amazon Elastic Container Service
* Google Cloud Services

## Classification des solutions identifiées en regard des critères, sur base d'éléments factuels référencés
| Solution | Docker | Connexion Sécuriser | prix/mois | green | BONUS |
|---|---|---|---|---|---|---|
| ACI | - | - | - | - | - | 180,000 vCPU seconds, 360,000 GiB seconds, 2 Million |
| ECS | - | - | - | - | - | 
| GCS | - | - | - | - | - | 
<table>
  <tr>
    <td>Solution</td>
    <td>Docker</td>
    <td>Connexion Sécuriser</td>
    <td colspan="3">Prix/mois</td>
    <td>green</td>
    <td colspan="3">BONUS</td>
  </tr>
  <tr>
    <td></td>
    <td></td>
    <td></td>
  </tr>
</table>
## Présentation du choix et justification de la solution sélectionnée
# Synthèse de la solution finale et de son architecture : Description de l'ensemble et identification des éléments importants de l'infrastructure.
# Bibliographie
## Prompts chatgpt
* What is the best way to host a docker container network online 
* Tell me about container as a service
* Can I setup a container network with amazon ecs
* Give me a list of pros and cons of using CaaS vs VPS for hosting a docker network