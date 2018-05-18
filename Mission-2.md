## Mission 2 : Base de données & Mail
### Mail
**Fichiers de configuration et installation**
- [Configuration Mail](https://github.com/AdrienNini/ProjetAdmin/tree/master/mail)
- [Installation du container](https://github.com/AdrienNini/ProjetAdmin/wiki/MAIL)

**Difficultés rencontrées :**
- Le seul réel problème rencontré fût avec les boîtes mail de Google.
  En effet, Google est extrêmement stricte en matière de spam, et malgré notre score au test du mail nous 
  arrivons toujours dans les spams des boîtes Google.
  Cela est principalement dû à quelques configurations DNS (conseillées par Google) que nous n’avons pas
  implémenté (ex : deux serveurs SOA ns1 et ns2).
  Une autre hypothèse est que Google attend que notre serveur mail soit effectif depuis minimum 3 mois
  pour vous considérer comme non-spam.

### Base de Données
**Fichiers de configuration et installation**
- [Configuration Base de Données](https://github.com/AdrienNini/ProjetAdmin/tree/master/database)
- [Installation du container](https://github.com/AdrienNini/ProjetAdmin/wiki/DB)

**Difficultés rencontrées :**
- L’installation de mysql ne nous a posé aucun soucis lors de l’installation dans un container ubuntu.
    Néanmoins, pour l’installer via un Dockerfile, il a fallu introduire un mot de passe en utilisant une
    redirection de l’output en input avec l’utilisation de trois chevrons “<”.
    L’inconvénient est que les containers ubuntu utilisent par défaut le dash et non le bash, il a donc fallu
    utiliser RUN ["/bin/bash", "-c", “Les commandes contenant les chevrons"] pour passer ce problème.
- Grâce à un tutoriel assez fourni, la base de données créée via le Dockerfile inclut déjà l’intégralité des
    tables et des informations pour les tests.
- Un problème restant est la difficulté de mettre en place une sécurité au niveau des mots de passe car la
    compréhension des variables d’environnement est requise et le temps imparti ne nous a pas permis de
    creuser aussi loin. Dès lors, les mots de passe apparaissent en clair dans les fichiers de configuration.