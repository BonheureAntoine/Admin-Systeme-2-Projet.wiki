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

Les CaaS avec un réseau virtuel est le choix posé. La gestion de l'infrastructure ainsi que la securite par la platforme ainsi que l'évolutivité des ressources utilise font de lui le bon choix.
## Traduction du choix d'architecture en schéma réseau
![image](https://user-images.githubusercontent.com/116933854/224796272-bce66b87-e629-4982-92d4-5ecca0907756.png)

# Choix des solutions d'hébergement
## Détermination des critères de choix en regard des besoins'
* suporte docker
* permet une connection sécurisée à distance
* permet une gestion des réseaux
* prix
* green
* BONUS : credit gratuit par mois

## Identification des solutions possibles
* Azure Container Instances (ACI)
* Amazon Elastic Container Service (ECS)
* Google Cloud Services (GCS)

## Classification des solutions identifiées en regard des critères, sur base d'éléments factuels référencés

<table>
  <tr>
    <td rowspan="2">Solution</td>
    <td rowspan="2">Docker</td>
    <td rowspan="2">Connexion Sécuriser</td>
    <td rowspan="2">Gestion Reseau</td>
    <td rowspan="2">green</td>
    <td colspan="3">Prix/mois</td>
    <td colspan="3">BONUS</td>
  </tr>
  <tr>
    <td>vcpu price/second</td>
    <td>data price</td>
    <td>price per request</td>
    <td>vcpu seconds</td>
    <td>GiB seconds</td>
    <td>requests</td>
  </tr>
  <tr>
    <td>ACI</td>
    <td></td>
    <td></td>
    <td></td>
    <td>yes<sup><a href="https://github.com/BonheureAntoine/Admin-Systeme-2-Projet/wiki/Analyse-cloud/#sources">[2]</a></sup></td>
    <td></td>
    <td></td>
    <td></td>
    <td>180,000<sup><a href="https://github.com/BonheureAntoine/Admin-Systeme-2-Projet/wiki/Analyse-cloud/#sources">[1]</a></sup></td>
    <td>360,000<sup><a href="https://github.com/BonheureAntoine/Admin-Systeme-2-Projet/wiki/Analyse-cloud/#sources">[1]</a></sup></td>
    <td>2 Million<sup><a href="https://github.com/BonheureAntoine/Admin-Systeme-2-Projet/wiki/Analyse-cloud/#sources">[1]</a></sup></td>
  </tr>
  <tr>
    <td>ECS</td>
    <td></td>
    <td></td>
    <td></td>
    <td>yes<sup><a href="https://github.com/BonheureAntoine/Admin-Systeme-2-Projet/wiki/Analyse-cloud/#sources">[4]</a></sup></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>GCS</td>
    <td></td>
    <td></td>
    <td></td>
    <td>yes<sup><a href="https://github.com/BonheureAntoine/Admin-Systeme-2-Projet/wiki/Analyse-cloud/#sources">[3]</a></sup></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
</table>

## Présentation du choix et justification de la solution sélectionnée
# Synthèse de la solution finale et de son architecture : Description de l'ensemble et identification des éléments importants de l'infrastructure.
# Bibliographie
## Prompts chatgpt

a^b
* What is the best way to host a docker container network online 
* Tell me about container as a service
* Can I setup a container network with amazon ecs
* Give me a list of pros and cons of using CaaS vs VPS for hosting a docker network
## Sources
1. https://azure.microsoft.com/en-us/pricing/details/container-instances/
2. https://azure.microsoft.com/en-us/explore/global-infrastructure/sustainability/#carbon-benefits
3. https://sustainability.google/
4. https://sustainability.aboutamazon.com/