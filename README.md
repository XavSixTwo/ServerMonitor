# Server Monitor

**Surveillez vos serveurs depuis la barre des menus de votre Mac, sans rien installer dessus.**

Server Monitor est une application macOS native qui se connecte à vos machines en SSH, lit leur état toutes les quelques secondes et vous prévient dès que quelque chose ne va pas. Aucun agent, aucun service, aucun compte : tout reste entre votre Mac et vos serveurs.

[**Télécharger la dernière version**](../../releases/latest)

![Vue d'ensemble d'un serveur : processeur, mémoire, stockage, Docker, réseau et sites web](01-vue-ensemble.png)

## Aperçu

**Un serveur d'un coup d'œil** : jauges en direct, courbes, état des disques et des sites web.

![Vue d'ensemble d'un hébergement mutualisé O2Switch](07-o2switch-vue-ensemble.png)

**Sites, certificats SSL et hébergement** : disponibilité, temps de réponse, expiration des certificats, espace Docker.

![Sites web, certificats SSL et espace Docker](02-sites-hebergement.png)

**Hébergement mutualisé (cPanel)** : espace disque, bande passante et bases de données.

![Hébergement cPanel et bases de données](06-o2switch-hebergement.png)

**Docker** : conteneurs regroupés par projet, ressources utilisées, démarrage, arrêt et journaux.

![Conteneurs Docker](03-docker.png)

**Processus** : les plus gourmands en processeur et en mémoire.

![Liste des processus](04-processus.png)

**Machine ComfyUI** : mémoire vidéo, processeur, file de générations.

![Surveillance d'une machine ComfyUI](08-comfyui.png)

**Réglages** : ce que chaque serveur affiche, adresse, sites à surveiller.

![Réglages d'un serveur](05-reglages.png)

## Ce que l'app surveille

- **Processeur, mémoire, disques, réseau et latence**, avec des jauges en direct et des courbes sur 24 heures.
- **Plusieurs serveurs à la fois** : Mac, Linux, FreeBSD / TrueNAS et NAS, y compris les hébergements mutualisés cPanel (comme O2Switch).
- **Santé des disques** : lecture SMART et état des volumes RAID, quand la machine les expose.
- **Docker** : liste des conteneurs, état et ressources utilisées, et taille des bases de données qu'ils hébergent.
- **Bases de données** : MySQL / MariaDB et PostgreSQL, en conteneur ou sur un hébergement mutualisé.
- **Machines Windows** équipées de ComfyUI.
- **Sites web** : disponibilité et temps de réponse.

## Pensé pour tourner en fond

- **Barre des menus** : l'état de tous vos serveurs en un coup d'œil, sans ouvrir de fenêtre.
- **Notifications d'alerte** quand un serveur ne répond plus ou qu'un indicateur devient préoccupant.
- **Historique conservé 24 heures**, même si vous fermez l'app. Une ligne grise indique clairement les périodes où rien n'a été mesuré (app fermée, Mac en veille).
- **Mises à jour intégrées** : l'app vérifie ici même s'il existe une nouvelle version et l'installe en un clic.
- **Icône du Dock au choix** : toujours, jamais, ou seulement quand une fenêtre est ouverte.

## Installation

1. Téléchargez `Server-Monitor-x.y.z.zip` dans la [dernière release](../../releases/latest) et décompressez-le.
2. Glissez **Server Monitor.app** dans le dossier **Applications**.
3. Au premier lancement, faites un **clic droit › Ouvrir** (l'app n'est pas encore notarisée par Apple). Si macOS bloque quand même, allez dans *Réglages Système › Confidentialité et sécurité* et cliquez sur **Ouvrir quand même**.

Configuration requise : macOS 13 ou plus récent.

📄 Un [mode d'emploi illustré en PDF](Server-Monitor-Installation.pdf) détaille ces étapes, avec les messages que macOS peut afficher.

## Premiers pas

1. Sur la machine à surveiller, activez l'accès SSH (sur un Mac : *Réglages Système › Général › Partage › Session à distance*).
2. Dans Server Monitor, ouvrez les réglages et ajoutez le serveur : adresse et nom de compte.
3. Cliquez sur **Installer la clé…** : l'app crée une clé dédiée et l'installe sur le serveur, vous n'avez plus de mot de passe à saisir.
4. Cliquez sur **Tester la connexion**.

Les alertes ne fonctionnent que lorsque l'app est ouverte et que votre Mac est éveillé.

## Vie privée

L'app ne contacte que vos propres serveurs, et GitHub pour vérifier les mises à jour. Elle n'envoie aucune donnée à un tiers.

## Mises à jour

Les versions sont numérotées `0.2.1`, `0.2.2`, `0.3.0`… Chaque version est publiée dans les [releases](../../releases) de ce dépôt. Dans l'app, *Réglages généraux › Mises à jour* permet de vérifier à la main ou de couper la vérification automatique.

---

Ce dépôt ne contient que les versions téléchargeables de l'application. Les exemples des captures d'écran utilisent des noms fictifs.
