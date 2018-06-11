# Installation Globale : 

Pour simplifier la configuration et l'installation, nous avons un `docker-compose` qui permet de lancer tous les container d'un même vps en même temps. 

Nous avons donc sur chaque vps un dossier `/home/adrien/services` qui contiendra le `docker-compose` ainsi que les dossier contenant la configuration des différents containers. 

## Pour le Web, DB et Dns :

Il faut tout d'abord télécharger le script `download.sh` via la commande suivante : 
```
$ curl -o download.sh https://raw.githubusercontent.com/AdrienNini/ProjetAdmin/master/docker-compose/vps-web/download.sh; chmod a+x ./download.sh
```
Ensuite, il faut exécuter ce script, il se chargera de créer tous les dossiers et sous-dossiers, télécharger tous les fichiers de config et le `docker-compose` ainsi que télécharger la dernière version des images. 
```
$ ./download.sh
```

## Pour le Mail et la VoIP : 

Il faut télécharger le script `download.sh` via la commande suivante : 
```
$ curl -o download.sh https://raw.githubusercontent.com/AdrienNini/ProjetAdmin/master/docker-compose/vps-com/download.sh; chmod a+x ./download.sh
```

Et ensuite exécuter ce script qui se chargera de créer les dossiers et de télécharger tous les fichiers nécessaires ainsi que télécharger la dernière version des images.
```
$ ./download.sh
```

***


On peut enfin démarrer tous les services en faisant : 
```
$ docker-compose up -d
```

