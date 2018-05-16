# TroubleShooting de Nginx : 

Pour obtenir plus d'informations en cas de mauvais fonctionnement du serveur web et pour les erreurs PHP, référez vous au logs.
Pour y accéder, ouvrez les fichiers suivants (dans le conteneur docker web) :

```
• /var/log/nginx/error.log
• /var/log/nginx/access.log
```

En cas de problème au niveau du PHP (hors erreurs due au code), vous trouverez des informations dans le fichier :

```
• /var/log/php7.0-fpm.log
```

