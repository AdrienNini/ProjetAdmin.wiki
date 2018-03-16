# Projet d'Administration Système - WoodyToys

## Description du client

L'entreprise WoodyToys est une entreprise qui fabrique de manière artisanale des jouets en bois.
Son infrastructure se base pour le moment sur un ERP en local et un site de vente en B2B (revendeurs). 

## Cahier des charges

- Mise en place d'un serveur web pour : 
    - Un site de vitrine ([wt1.ephec-ti.be](http://www.wt1.ephec-ti.be))
    - Un site de vente b2b ([b2b.wt1.ephec-ti.be](http://b2b.wt1.ephec-ti.be))
    - Un intranet uniquement accessible depuis le réseau interne ([intranet.ephec-ti.be](http://intranet.ephec-ti.be))
- Mise en place d'un serveur DNS : 
    - SOA : accessible depuis l'extérieur
    - Résolveur : accessible uniquement au réseau interne

# Schémas

## Schéma Logique
![logique](https://raw.githubusercontent.com/AdrienNini/ProjetAdmin/Delivrable/Schéma/Logique.png)
## Schéma Physique
![physique](https://raw.githubusercontent.com/AdrienNini/ProjetAdmin/Delivrable/Schéma/Physique.png)
# Missions
## Mission 1 : WEB & DNS
### DNS
**Difficultés rencontrées :**
- Partir de zéro pour la création du Dockerfile pour bind9 fût un challenge. Etant donné que la configuration
    de DNS était quelque chose de nouveau pour nous, il nous a fallu un temps d’adaptation pour transcrire
    nos connaissances théoriques à la pratique.
- On a commencé par configurer un serveur DNS directement depuis l’intérieur d’un container docker.
    Ensuite, lorsque nous avons compris comment se passait la configuration, nous nous sommes lancés dans
    la création d’un Dockerfile personnalisé.
- A un point donné, nous avions un SOA qui fonctionnait correctement mais nous n’arrivions pas à faire
    fonctionner le résolveur. Après quelques recherches sur la question, le fait d’inverser la view internal et
    la view external dans le fichier named.conf.local a résolu notre problèmes.

### WEB
**Difficultés rencontrées :**
- Nous avons d’abord testé toutes les configurations dans un container Docker et, lorsqu’elles étaient
    correctes, nous nous sommes attelés à la création du Dockerfile.
- Nginx est assez facile à mettre en place, les difficultés ont été rencontrée lors de l’écriture du Dockerfile.
    Il fallait en effet apprendre la syntaxe de ce dernier.
- L’installation de PHP sur le serveur n’a pas posé de réels problèmes, hormis l’implémentation dans le
    Dockerfile.

### Base de Données
**Difficultés rencontrées :**
- L’installation de mysql ne nous a posé aucun soucis lors de l’installation dans un container ubuntu.
    Néanmoins, pour l’installer via un Dockerfile, il a fallu introduire un mot de passe en utilisant une
    redirection de l’output en input avec l’utilisation de trois chevrons “<”.
    L’inconvénient est que les containers ubuntu utilisent par défaut le dash et non le bash, il a donc fallu
    utiliser RUN ["/bin/bash", "-c", “Les commandes contenant les chevrons"] pour passer ce problème.
- Grâce à un tutoriel assez fourni, la base de données créée via le Dockerfile inclut déjà l’intégralité des
    tables et des informations pour les tests.
- Un problème restant est la difficulté de mettre en place une sécurité au niveau des mots de passe car la
    compréhension des variables d’environnement est requise et le temps imparti ne nous a pas permis de
    creuser aussi loin. Dès lors, les mots de passe apparaissent en clair dans les fichiers de configuration.