# Installation de l'image : 

Télécharger la dernière version de l'image : 
```
$ docker pull adrien97nini/wt_voip:latest
```
Télécharger le fichier download.sh pour récupérer facilement toute la config : 
```
$ curl -o download.sh https://raw.githubusercontent.com/AdrienNini/ProjetAdmin/master/voip/download.sh; chmod a+x ./download.sh
```
Démarrer le service : 
```
$ docker-compose up -d
```