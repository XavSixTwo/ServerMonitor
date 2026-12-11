# Server Monitor

🇫🇷 Français · [🇬🇧 English](README.en.md)

**Surveillez vos serveurs depuis la barre des menus de votre Mac, sans rien installer dessus.**

Server Monitor est une application macOS native qui se connecte à vos machines en SSH, lit leur état toutes les quelques secondes et vous prévient dès que quelque chose ne va pas. Aucun agent, aucun service, aucun compte : tout reste entre votre Mac et vos serveurs.

[**Télécharger la dernière version**](../../releases/latest)

## Ce que l'app surveille

- **Processeur, mémoire, disques, réseau et latence**, avec des jauges en direct et des courbes sur 24 heures.
- **Plusieurs serveurs à la fois** : Mac, Linux, FreeBSD / TrueNAS et NAS, y compris les hébergements mutualisés cPanel (comme O2Switch).
- **Santé des disques** : lecture SMART et état des volumes RAID, quand la machine les expose.
- **Docker** : liste des conteneurs, état et ressources utilisées, et taille des bases de données qu'ils hébergent.
- **Bases de données** : MySQL / MariaDB, PostgreSQL, MongoDB, ClickHouse, SQL Server et Redis, en conteneur, installées directement sur le serveur ou sur un hébergement mutualisé.
- **Machines Windows** équipées de ComfyUI.
- **Sites web** : disponibilité et temps de réponse.

## Pensé pour tourner en fond

- **Barre des menus** : l'état de tous vos serveurs en un coup d'œil, sans ouvrir de fenêtre.
- **Notifications d'alerte** quand un serveur ne répond plus ou qu'un indicateur devient préoccupant.
- **Historique conservé 24 heures**, même si vous fermez l'app. Une ligne grise indique clairement les périodes où rien n'a été mesuré (app fermée, Mac en veille).
- **Mises à jour intégrées** : l'app vérifie ici même s'il existe une nouvelle version et l'installe en un clic.

## Installation

1. Téléchargez `Server-Monitor-x.y.z.zip` dans la [dernière release](../../releases/latest) et décompressez-le.
2. Glissez **Server Monitor.app** dans le dossier **Applications**.
3. Au premier lancement, faites un **clic droit › Ouvrir** (l'app n'est pas encore notarisée par Apple). Si macOS bloque quand même, allez dans *Réglages Système › Confidentialité et sécurité* et cliquez sur **Ouvrir quand même**.

Configuration requise : macOS 13 ou plus récent (Mac Apple silicon ou Intel).

## Premiers pas

1. Sur la machine à surveiller, activez l'accès SSH (sur un Mac : *Réglages Système › Général › Partage › Session à distance*).
2. Dans Server Monitor, ouvrez les réglages et ajoutez le serveur : adresse et nom de compte.
3. Cliquez sur **Installer la clé…** : l'app crée une clé dédiée et l'installe sur le serveur, vous n'avez plus de mot de passe à saisir. Si la connexion par mot de passe est désactivée (serveurs cloud, par exemple), cliquez plutôt sur **Copier ma clé publique** et collez-la dans `~/.ssh/authorized_keys` ou dans la console de l'hébergeur.
4. Cliquez sur **Tester la connexion**.

Les alertes ne fonctionnent que lorsque l'app est ouverte et que votre Mac est éveillé.

## Vie privée

L'app ne contacte que vos propres serveurs, et GitHub pour vérifier les mises à jour. Elle n'envoie aucune donnée à un tiers.

## Mises à jour

Les versions sont numérotées `0.2.1`, `0.2.2`, `0.3.0`… Chaque version est publiée dans les [releases](../../releases) de ce dépôt. Dans l'app, *Réglages généraux › Mises à jour* permet de vérifier à la main ou de couper la vérification automatique.

---

Ce dépôt ne contient que les versions téléchargeables de l'application.
