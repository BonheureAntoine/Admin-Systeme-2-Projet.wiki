# Identification des besoins

* Héberger en ligne ses services informatiques
* Accéder sécurement à distance à ses containers
* Avoir un système facile à migrer
# Identification des choix architecturaux à poser :
## Discussion des alternatives possibles
## VPS:

Selon google<sup>1</sup> :
Un VPS, ou serveur privé virtuel, est une machine virtuelle qui fournit des ressources de serveur virtualisées sur un serveur physique partagé avec d'autres utilisateurs. Avec l'hébergement VPS, vous bénéficiez d'un espace serveur dédié avec une quantité réservée de ressources, ce qui vous offre plus de possibilités de contrôle et de personnalisation qu'un hébergement partagé. 

## VM <sup>2</sup>:

Une VM ou machine virtuel ressemble a un VPS. La difference est que la machine virtuelle a une isolation plus complete que le vps et structurer de maniere differente. Le systeme d'operation du systeme hote etant partager sur un vps il peut y avoir des echanges entre utilisateur. Une autre difference est que les vms sont mieux departager au niveau des ressources alloues. Si un vps sur un serveur a besoin de toute les ressources il essaieras de les prendre et sera limiter par la machine physique. Une VM a un cpu virtuel qui lui est allouer et il n'utilisera que ses ressources a lui, qui peuvent en plus etre partager par plusieurs machine physique.

## CaaS <sup>3</sup>:

Les CaaS ou container as a service sont des containers héberger sur cloud mise a disposition par un fournisseur. Celui ci prend donc en charge la mise en place ainsi que la gestion de l'infrastructure (serveur, réseau, stockage et orchestration). Le fournisseur prend aussi en charge le maintient de la sécurité et les patchs.

## ...aaS:

Il existe bien d'autre solution d'hebergement cloud as a Service. IaaS, Infrastructure as a Service, qui revient a la meme chose qu'une machine virtuelle dans le cloud et qui represente la base sur laquelle tous les autres aaS dependent. PaaS, qui vise a enlever entierment la gestion de l'infrastructure pour que les developpeurs puissent se concentrer sur un niveau logique plus haut. Cela n'est pas ideal pour le client car il veut utiliser des conteneurs et pouvoir gerer leur reseau ce qui n'est pas possible avec PaaS<sup>4</sup> du au niveau d'abstraction.

## Justification du choix posé

Le choix a faire est donc entre vm et CaaS. S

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
    <td colspan="2">Prix/heure</td>
    <td colspan="3">BONUS</td>
  </tr>
  <tr>
    <td>vcpu price/second</td>
    <td>data price</td>
    <td>vcpu seconds</td>
    <td>GiB seconds</td>
    <td>requests</td>
  </tr>
  <tr>
    <td>ACI</td>
    <td>yes<sup><a href="https://github.com/BonheureAntoine/Admin-Systeme-2-Projet/wiki/Analyse-cloud/#sources">[8]</td>
    <td>vnet<sup><a href="https://github.com/BonheureAntoine/Admin-Systeme-2-Projet/wiki/Analyse-cloud/#sources">[5]</td>
    <td>vnet<sup><a href="https://github.com/BonheureAntoine/Admin-Systeme-2-Projet/wiki/Analyse-cloud/#sources">[5]</td>
    <td>yes<sup><a href="https://github.com/BonheureAntoine/Admin-Systeme-2-Projet/wiki/Analyse-cloud/#sources">[2]</a></sup></td>
    <td>€0.00506 per GB<sup><a href="https://github.com/BonheureAntoine/Admin-Systeme-2-Projet/wiki/Analyse-cloud/#sources">[1]</a></sup></td>
    <td>€0.04611 per vCPU<sup><a href="https://github.com/BonheureAntoine/Admin-Systeme-2-Projet/wiki/Analyse-cloud/#sources">[1]</a></sup></td>
    <td>180,000<sup><a href="https://github.com/BonheureAntoine/Admin-Systeme-2-Projet/wiki/Analyse-cloud/#sources">[1]</a></sup></td>
    <td>360,000<sup><a href="https://github.com/BonheureAntoine/Admin-Systeme-2-Projet/wiki/Analyse-cloud/#sources">[1]</a></sup></td>
    <td>2 Million<sup><a href="https://github.com/BonheureAntoine/Admin-Systeme-2-Projet/wiki/Analyse-cloud/#sources">[1]</a></sup></td>
  </tr>
  <tr>
    <td>ECS</td>
    <td>yes<sup><a href="https://github.com/BonheureAntoine/Admin-Systeme-2-Projet/wiki/Analyse-cloud/#sources">[9]</td>
    <td>vpc<sup><a href="https://github.com/BonheureAntoine/Admin-Systeme-2-Projet/wiki/Analyse-cloud/#sources">[6]</td>
    <td>vpc<sup><a href="https://github.com/BonheureAntoine/Admin-Systeme-2-Projet/wiki/Analyse-cloud/#sources">[6]</td>
    <td>yes<sup><a href="https://github.com/BonheureAntoine/Admin-Systeme-2-Projet/wiki/Analyse-cloud/#sources">[4]</a></sup></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>GCS</td>
    <td>yes<sup><a href="https://github.com/BonheureAntoine/Admin-Systeme-2-Projet/wiki/Analyse-cloud/#sources">[10]</td>
    <td>vpc<sup><a href="https://github.com/BonheureAntoine/Admin-Systeme-2-Projet/wiki/Analyse-cloud/#sources">[7]</td>
    <td>vpc<sup><a href="https://github.com/BonheureAntoine/Admin-Systeme-2-Projet/wiki/Analyse-cloud/#sources">[7]</td>
    <td>yes<sup><a href="https://github.com/BonheureAntoine/Admin-Systeme-2-Projet/wiki/Analyse-cloud/#sources">[3]</a></sup></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
</table>

## Présentation du choix et justification de la solution sélectionnée
Le choix fait est ACI. Les trois choix présenter ci dessus se ressemble fortement, ils on tous les memes capacités technique en ce qui concerne un projet de cet envergure. Cela va de même pour les crédits gratuit, nous ne pensons pas les dépasser dans le cadre du prototypage du service et meme en deployement en vue du fait que c'est une petite entreprise qui fonctionne en b2b et que le traffic que recevra l'entreprise ne sera pas énorme. Ce qui le départage des autres est le fait que l'un des membres du groupe de dévelopement a déja travailler avec l'environnement azure ce qui permettra d'avancer plus vite et de couter moins cher au client.
# Synthèse de la solution finale et de son architecture : Description de l'ensemble et identification des éléments importants de l'infrastructure.
La solution finale comprendra deux grande partie: la partie onprem et la partie cloud. Pour la partie onprem, ou on premises, il y a deux lieux physiques qui ont chacun leur sous réseaux. Chaque lieux aura un portail au vNet Azure par lequel passera tout le traffic internet. Les services héberger sur cloud feront partie du même réseau virtuel ce qui permetra l'accès facile et sécuriser.
# Bibliographie
## Prompts chatgpt
* What is the best way to host a docker container network online 
* Tell me about container as a service
* Can I setup a container network with amazon ecs
* Give me a list of pros and cons of using CaaS vs VPS for hosting a docker network
## Sources (convention AAPS OPEN)
1. Qu'est-CE Qu'un serveur Privé Virtuel (VPS) ? &nbsp;|&nbsp; google&nbsp;cloud &nbsp;|&nbsp; google cloud. In: Google. https://cloud.google.com/learn/what-is-a-virtual-private-server?hl=fr. Accessed 17 Mar 2023 

2. May R (2017) Enterprise hosting virtual private servers vs VMware Virtual Machines. In: Compare the Cloud. https://www.comparethecloud.net/uncategorized/enterprise-hosting-virtual-private-servers-vs-vmware-virtual-machines/#:~:text=A%20VPS%20is%20a%20physical,with%20its%20own%20dedicated%20resources. Accessed 17 Mar 2023 

3. Atlassian Containers as a Service. In: Atlassian. https://www.atlassian.com/microservices/cloud-computing/containers-as-a-service. Accessed 20 Mar 2023 


1. https://azure.microsoft.com/en-us/pricing/details/container-instances/
2. https://azure.microsoft.com/en-us/explore/global-infrastructure/sustainability/#carbon-benefits
3. https://sustainability.google/
4. https://sustainability.aboutamazon.com/
5. https://learn.microsoft.com/en-us/azure/virtual-network/virtual-networks-overview
6. https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html
7. https://cloud.google.com/vpc/docs/vpc
8. https://docs.docker.com/cloud/aci-integration/
9. https://docs.docker.com/cloud/ecs-integration/
10. https://towardsdatascience.com/how-to-deploy-docker-containers-to-the-cloud-b4d89b2c6c31