# Installation de l'image : 

Télécharger la dernière version de l'image : 
```
$ docker pull adrien97nini/wt_web:latest
```

Arrêter et supprimer le container web actuel : 
```
$ docker stop web
$ docker rm web
```

Démarrer un nouveau container sur base de la nouvelle image  : 
```
$ docker run -d -v /home/dev/www:/var/www -p 80:80 -p 443:443 --name web adrien97nini/wt_web:latest
```

Placer les fichiers du sites web dans le dossier /home/dev/www de la machine hôte