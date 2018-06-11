# TroubleShooting de Mysql: 

Pour obtenir plus d'informations en cas de mauvais fonctionnement de la base de données, référez-vous aux logs.
Pour y accéder, ouvrez les fichiers suivants (dans le conteneur docker db) :

```
• /var/mysql/mysql.log
```

Et vous pouvez vérifier directement des erreurs de requêtes depuis vos pages web en ajoutant cette ligne de code dans votre fichier php lors de votre connexion à votre base de données :
```
$dbh->setAttribute(PDO::ATTR_ERRMODE, PDO::ERRMODE_EXCEPTION);
```