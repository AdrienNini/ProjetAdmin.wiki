## Mission 3 : VoIP & Https
### VoIP
**Fichiers de configuration et installation**
- [Configuration de la VoIP](https://github.com/AdrienNini/ProjetAdmin/tree/master/voip)
- [Installation du container](https://github.com/AdrienNini/ProjetAdmin/wiki/VoIP)

**Difficultés rencontrées :**
- Après l’étape de recherche et de compréhension des fichiers de configuration, qui était
  l’étape la plus longue, l’étape de la configuration fût simple et rapide grâce à toute la
  documentation et aux ressources mises à notre disposition.
- Une piste d’amélioration serait de changer le système de numéro général de la comptabilité.
  Pour le moment, lorsque l’on appelle le numéro de la compta, un premier numéro sonne,
  ensuite le suivant si le premier n’as pas répondu. Il faudrait configurer ce numéro de manière
  à ce que tous les téléphones des comptables sonnent en même temps.

### WEB - HTTPS
**Fichiers de configuration et installation**
- [Configuration Web](https://github.com/AdrienNini/ProjetAdmin/tree/master/nginx)
- [Installation du container](https://github.com/AdrienNini/ProjetAdmin/wiki/NGINX)

**Difficultés rencontrées :**
- La mise en place du protocole https a été plus compliqué à mettre en place que prévu.
  Nous avons heureusement trouvé un site https ://www.sslforfree.com/ qui permet d’obtenir
  rapidement les certificats nécessaires. Les sites wt1.ephec-ti.be et b2b.wt1.ephec-ti.be
  utilisent le protocole contrairement à l’intranet. En effet, l’intranet étant inaccessible aux
  personnes extérieures à l’entreprise, le site délivrant les certificats ne peut pas le vérifier.
  Une solution serait de désactiver le blocage de l’intranet le temps de demander le certificat.
