# Cahier des charges

## 1. Contexte et définition du problème
Dans le cadre de ce projet j'ai fait appel à plusieurs clients qui m'ont tous parler des fonctionnalités dont il avait absolument besoin et ces fonctionnalitées se retrouvent dans ce cahier des charges. Mes clients sont principalement des propriétaires de chiens, certains utilise déjà des gps d'autres pas. J'ai aussi fait appel à des professionnels du milieu donc des dogsitteur et des éducateurs canins.
L'utilisateur principal du système est un propriétaire de chien qui souhaite pouvoir suivre et retrouver son animal facilement. L'utlisateur se servira principalement de l'application dans le cadre de promenade ou activité sportive mais aussi pour vérifier que son chien ne sorte pas de la maison quand il n'est pas présent.

## 2. Objectifs du projet

L'objectif prinicpal est que le produit soit utilisable dans un maximum de milieu (urbain, rural, forestier, balnéaire, etc). Il doit aussi être prévenu quand son chien quitte son domicile et qu'il ne se trouve pas avec lui. Il peut accéder à un historique de promenade effectuée avec un moyen de pouvoir suivre une progression au cours du temps. En cas de perte l'utilisateur peut partage la localisation temporairement d'un de ses chiens à un autre utilisateur.
Le projet se veut utilisable par n'importe qui et open source.
Le projet sera sous forme d'application téléphone.

## 3. Périmètre et limites
Dans un premier temps le produit doit fonctionner partout en Belgique. Il devrait aussi fonctionner dans les pays frontalier à la Belgique, la France, l'Allemagne, les Pays-Bas, le Luxembourg et pour finir dans toute l'Europe.
Il doit fonctionner dans tout les milieux extérieurs.
Les utilisateurs sont toute personne qui possède un chien et qui veut connaître sa position et l'évolution du temps/distance de promnade avec un téléphone assez récent et à jour. (Les appareils apple ne seront peut-être pas pris en compte).

## 4. Fonctionnalités attendues
### Fonctions principales
- Afficher sur une carte la localisation du chien.
- Enregistrer automatiquement des déplacements après une promenade.
- Consulter la position et l'historique dans l'application.
- Activer le mode de recherche avec une fréquence de localisation augmentée.
- Exporater des données.
- Partager temporairerement ou de façon permanente l'accès à la locatisation d'un chien.
- Recevoir une alerte dans le cas où un chien sort d'une zone définie sans la présence d'un propriétaire.

### Fonctions secondaires
- Générer un son, une faible vibration ou un signal lumineux sur le collier.
- Lancer une activité sportive canine avec enregistrement des données et rapport d'activité.

## 5. Contraintes techniques et autres
- Faible consommation d'énergie du dispositif porté par le chien.
- Communication et accès aux données sécurisés.
- Ne pas avoir besoin d'un abonnement mensuel.
- Avoir minimum 3km de porté de communication entre le collier et le boîter du propriétaire.
- La visualisation de la localisation doit être simple et intuitive et doit être visible sur l'application en moins de 10 secondes.
- Il doit être possible de visuliser au moins 4 chiens sur la carte en simultané.
- L'application doit être facile à maintenir.
- S'il y a un serveur, il ne doit pas être nécessaire pour faire fonctionner le suivi local.

## 6. Livrables et échéances
Le projet a pour but d'être fait en un quadrimèstre scolaire. Il consiste en un rapport et une démonstration et défense orale.

## 7. Critères de validation / acceptation
- Il est possible de visualiser une position en mouvement d'un des colliers gps et de le retrouver à l'aide de l'application.
- Je peux observer une promenade faites précédements.

## 8. Ressources
Je vais utiliser des `ESP32-S3` comme microcontrolleur parce qu'ils prennent en charge le *wifi* et le *bluetooth*. Je vais aussi avoir besoin de puces GPS (surement une u-blox). Des batteries `Li-Po` avec régulatuer de tension, un module chargeur (`TP4056`) et un capteur de courant et tension ('INA219`). Un *IMU* (unité de mesure inertie) pour gérer les déplacement mais aussi l'utiliser comme accéléromètre et gyroscope. Une bande LEDs et un vibreur.

Si je dois utiliser un serveur j'hébergerais les services sur une VM sur mon propre serveur proxmox, je ferais en sorte que ce soit facilement portable sur un autre serveur privé et que le serveur ne soit pas obligatoire pour avoir la plus part des fonctionnalités. Le serveur ne serait nécessaire que pour avoir plusieurs téléphones en même temps connecté à un traceur GPS.

