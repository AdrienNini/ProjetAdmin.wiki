# Installation et lancement du container Mail

**Basé sur l'image  de [tvial/docker-mailserver](https://hub.docker.com/r/tvial/docker-mailserver/).
Plus d'informations sur son fonctionnement et sa configuration sur [ce repository](https://github.com/tomav/docker-mailserver)**

Télécharger le script download.sh depuis le repository GitHub : 
```
$ curl -o download.sh https://raw.githubusercontent.com/AdrienNini/ProjetAdmin/dev/mail/download.sh; chmod a+x ./download.sh
```

Exécuter le script : 
```
$ ./download.sh
```

Démarrer le container avec docker compose : 
```
$ docker-compose up -d mail
```
