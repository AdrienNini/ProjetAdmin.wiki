## Mission 1 : WEB & DNS
### DNS
**Fichiers de configuration et installation**
- [Configuration DNS](https://github.com/AdrienNini/ProjetAdmin/tree/Delivrable/dns/SOA)
- [Installation du container](https://github.com/AdrienNini/ProjetAdmin/wiki/BIND)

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
**Fichiers de configuration et installation**
- [Configuration Web](https://github.com/AdrienNini/ProjetAdmin/tree/Delivrable/nginx)
- [Installation du container](https://github.com/AdrienNini/ProjetAdmin/wiki/NGINX)

**Difficultés rencontrées :**
- Nous avons d’abord testé toutes les configurations dans un container Docker et, lorsqu’elles étaient
    correctes, nous nous sommes attelés à la création du Dockerfile.
- Nginx est assez facile à mettre en place, les difficultés ont été rencontrée lors de l’écriture du Dockerfile.
    Il fallait en effet apprendre la syntaxe de ce dernier.
- L’installation de PHP sur le serveur n’a pas posé de réels problèmes, hormis l’implémentation dans le
    Dockerfile.

### Base de Données
**Fichiers de configuration et installation**
- [Configuration Base de Données](https://github.com/AdrienNini/ProjetAdmin/tree/Delivrable/database)
- [Installation du container](https://github.com/AdrienNini/ProjetAdmin/wiki/DB)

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