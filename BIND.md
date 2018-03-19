# Installation de l'image Bind9

Télécharger la dernière version de l'image :
```
$ docker pull adrien97nini/wt_soa:latest
```

Arrêter et supprimer le container Bind9 actuel : 
```
$ docker stop soa
$ docker rm soa
```

Démarrer un nouveau container sur base de la nouvelle image : 
```
$ docker run -d -p 53:53 -p 53:53/udp --name soa adrien97nini/wt_soa:latest
```

