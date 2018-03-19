# Installation de l'image MySQL

Télécharger la dernière version de l'image:
```
$ docker pull adrien97nini/wt_db:latest
```

Arrêter et supprimer le container db actuel :
```
$ docker stop db
$ docker rm db
```

Démarrer un nouveau container sur base de la nouvelle image :
```
$ docker run --name db adrien97nini/wt_db:latest
```