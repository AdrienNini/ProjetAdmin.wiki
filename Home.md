# Projet d'Administration Système - WoodyToys

## Description du client

L'entreprise WoodyToys est une entreprise qui fabrique de manière artisanale des jouets en bois.
Son infrastructure se base pour le moment sur un ERP en local et un site de vente en B2B (revendeurs). 

## Cahier des charges

- Mise en place d'un serveur web pour : 
    - [x] Un site de vitrine ([wt1.ephec-ti.be](https://www.wt1.ephec-ti.be))
    - [x] Un site de vente b2b ([b2b.wt1.ephec-ti.be](https://b2b.wt1.ephec-ti.be))
    - [x] Un intranet uniquement accessible depuis le réseau interne ([intranet.wt1.ephec-ti.be](http://intranet.wt1.ephec-ti.be))
- Mise en place d'un serveur DNS : 
    - [x] SOA : accessible depuis l'extérieur
    - [x] Résolveur : accessible uniquement au réseau interne
- Mise en place d'un serveur Mail : 
    - [x] Adresses pour les employés nom.prenom@wt1.ephec-ti.be
    - [x] Adresses génériques pour les services principaux (contact client, b2b,...)
- Mise en place de la VoIP : 
    - [x] Ajout d'un service de VoIP pour les différents départements
    - [x] Les ouvriers travaillant à l’atelier disposent d’un poste de téléphonie IP, ils peuvent joindre les autres 
      départements internes.
    - [x] Les comptables, les commerciaux, le directeur et la secrétaire ont un softphone installé sur leurs ordinateurs.
    - [x] Les commerciaux peuvent appeler tout le monde aussi bien en externe qu’en interne (sauf le directeur). Ils 
      possèdent aussi un smartphone afin de rester joignable lors de leurs déplacements.
    - [x] Le service comptable possède deux postes possédant un numéro unique. Lorsqu’on appelle le service, les deux 
      téléphones sonnent. Chaque poste a également un numéro unique.
    - [x] La secrétaire et le directeur peuvent joindre tous les postes de l’entreprise mais seule la secrétaire est 
      capable de joindre le directeur. Elle se charge donc de transférer les appels.
    - [x] Tous les départements ont une boîte vocale.

# Schémas

## Schéma Logique
![logique](https://raw.githubusercontent.com/AdrienNini/ProjetAdmin/master/Sch%C3%A9ma/DiagramLogical.png)
## Schéma Physique
![physique](https://raw.githubusercontent.com/AdrienNini/ProjetAdmin/master/Sch%C3%A9ma/Physique.png)
# Missions
* [Mission 1: WEB & DNS](https://github.com/AdrienNini/ProjetAdmin/wiki/Mission-1)
* [Mission 2: Base de données & Mail](https://github.com/AdrienNini/ProjetAdmin/wiki/Mission-2)
* [Mission 3: VoIP & HTTPS](https://github.com/AdrienNini/ProjetAdmin/wiki/Mission-3)
* [Mission 4: VoIP suite](https://github.com/AdrienNini/ProjetAdmin/wiki/Mission-4)