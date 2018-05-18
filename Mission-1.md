## Mission 1 : WEB & DNS
### DNS
**Fichiers de configuration et installation**
- [Configuration DNS](https://github.com/AdrienNini/ProjetAdmin/tree/master/dns/SOA)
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
- [Configuration Web](https://github.com/AdrienNini/ProjetAdmin/tree/master/nginx)
- [Installation du container](https://github.com/AdrienNini/ProjetAdmin/wiki/NGINX)

**Difficultés rencontrées :**
- Nous avons d’abord testé toutes les configurations dans un container Docker et, lorsqu’elles étaient
    correctes, nous nous sommes attelés à la création du Dockerfile.
- Nginx est assez facile à mettre en place, les difficultés ont été rencontrée lors de l’écriture du Dockerfile.
    Il fallait en effet apprendre la syntaxe de ce dernier.
- L’installation de PHP sur le serveur n’a pas posé de réels problèmes, hormis l’implémentation dans le
    Dockerfile.