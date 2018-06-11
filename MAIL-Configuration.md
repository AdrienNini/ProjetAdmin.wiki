# Configuration : 

Après avoir installer tous les fichiers de config nécessaire via [cette procédure](https://github.com/AdrienNini/ProjetAdmin/wiki/MAIL), vous pouvez configurer facilement le mail via le script `./setup.sh`

Exemple : 
```
$ ./setup.sh email add <user@domain> [<password>] // Ajoute une adresse email
$ ./setup.sh config dkim // Génère les clés DKIM
$ ./setup.sh alias add <email> <recipient> // Configure un alias d'une adresse vers une autre
```

Pour connaitre l'ensemble des commandes disponibles, il suffit de taper `./setup.sh` sans arguments et une liste des commandes s'affichera.

**Plus d'informations sur son fonctionnement et sa configuration sur [ce repository](https://github.com/tomav/docker-mailserver)**