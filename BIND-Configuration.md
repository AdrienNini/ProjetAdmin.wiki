# Configuration : 

Pour changer la configuration de BIND, modifiez les fichiers suivants :

Modification de la configuration des ACL et des zones (interne et externe) : 
```
• /etc/bind/named.conf.local
```

Modification d'un fichier de zone : 
```
• /etc/bind/db.wt1.ephec-ti.be
• /etc/bind/db.internal.wt1.ephec-ti.be
```

Dans un soucis de simplicité pour l'utilisateur, des volumes sont configurés entre la machine hôte et le container dns. Cela permet de modifier les fichiers de configuration et de zones sans entrer dans le container et sans le redémarrer. 

Ces fichiers se trouvent dans le dossier home (`~/`) de l'utilisateur qui à installer le service : 
```
• ~/soa/config/
```
