# Installation de l'image Bind9

Télécharger la dernière version de l'image :
```
$ docker pull adrien97nini/wt_soa:latest
```

Télécharger le script `download.sh` :
```
$ curl -o download.sh https://raw.githubusercontent.com/AdrienNini/ProjetAdmin/master/dns/SOA/download.sh; chmod a+x ./download.sh; 
```

Démarrer un nouveau container sur avec le `docker-compose.yml` : 
```
$ docker-compose up -d
```
