# Nouveautés

🇫🇷 Français · [🇬🇧 English](WHATS-NEW.md) · [Retour au README](README.md)

Les changements importants de Server Monitor depuis ses débuts. Le détail des dernières versions est sur la page des [versions](../../releases).

## 0.2.27
- **ComfyUI** : les mesures processeur et GPU reviennent seules après une veille du PC ou du Mac, ou un redémarrage de ComfyUI : une connexion qui ne transmet plus rien depuis 90 s est rouverte, sans attendre une réponse qui ne viendrait jamais.

## 0.2.26
- **ComfyUI** : les mesures processeur et GPU ne disparaissent plus quand deux extensions de surveillance (UmeAiRT, Crystools…) diffusent en même temps et que l'une a son moniteur coupé. Petit diagnostic sous les tuiles quand une mesure manque.
- **Tuile Processeur** de ComfyUI : seulement le pic (et la température si l'extension la fournit).

## 0.2.25
- **ComfyUI** : les mesures processeur et GPU reviennent toutes seules si leur connexion s'arrête (par exemple après une veille). Vérification légère toutes les 30 s, reconnexion seulement si ComfyUI répond ; option dans les réglages du serveur.

## 0.2.24
- **Terminal SSH** : nouveau bouton dans la barre d'outils (à côté du Partage d'écran) qui ouvre une session SSH sur le serveur dans le Terminal, avec la clé de l'app. Clic droit sur un serveur de la barre latérale : « Terminal SSH » et « Partage d'écran ».

## 0.2.23
- **Barre des menus** : la jauge « Disque » suit le disque choisi dans la tuile Stockage du tableau de bord.
- **Icônes des serveurs** : option « Remplir tout l'espace », fond de la couleur des bords du logo (les deux se combinent) et sélecteur de couleur pour personnaliser le fond.

## 0.2.22
- **Barre des menus** : les icônes des serveurs en haut du panneau, avec une pastille d'état (vert, orange, rouge) ; un clic ouvre le serveur.
- **Docker** : l'espace occupé par les dossiers du serveur montés dans les conteneurs est mesuré et affiché.
- **Icônes plus nettes** : coins moins arrondis, logo qui occupe toute l'icône.
- **Réglages généraux** : fenêtre redimensionnable, avec ascenseur pour les petits écrans.

## 0.2.21
- **Veille** : fin des fausses alertes au réveil du Mac (« site injoignable » ou « serveur hors ligne » suivis d'un retour en ligne quelques secondes plus tard).

## 0.2.20
- **GPU ComfyUI** : tuile et graphique « Charge GPU » (charge, température, pics) ; la tuile VRAM n'affiche plus que la mémoire vidéo.
- **Barre d'actualisation** synchronisée avec l'arrivée des nouvelles données.
- Les nouvelles tuiles se placent à côté de leurs voisines, même avec une disposition personnalisée.

## 0.2.19
- **Interface anglaise complète** : durées, dates, unités, états des conteneurs et libellés s'affichent aussi en anglais quand l'app est réglée en anglais.

## 0.2.17
- **Beaucoup moins de processeur** : le contenu des fenêtres n'est plus recalculé quand elles sont fermées, réduites ou masquées (environ 1 % avec la seule barre des menus).
- **Mode économie d'énergie** : sans fenêtre ouverte, les mesures s'espacent (15 s par défaut, réglable). Les alertes restent actives.

## 0.2.7
- **Interface en anglais** : l'app suit la langue du Mac (français, sinon anglais). README et notice d'installation disponibles en anglais.

## 0.2.6
- **Application universelle** : fonctionne sur les Mac Apple Silicon et Intel.
- **Plus de moteurs de bases de données** : MariaDB / MySQL, PostgreSQL, MongoDB, ClickHouse, SQL Server et Redis, installés directement sur le serveur ou en conteneur Docker.
- **Mise à jour disponible** : une indication discrète dans le tableau de bord et dans le panneau de la barre des menus.

## 0.2.4
- **Icône du Dock au choix** : toujours, jamais, ou seulement quand une fenêtre est ouverte.

## 0.2.1
- **Mises à jour intégrées** : l'app vérifie sur GitHub s'il existe une nouvelle version et l'installe en un clic.
- **App signée** : les autorisations macOS accordées survivent aux mises à jour.

## Les débuts (0.1 et 0.2)
- **Serveurs Mac, Linux, FreeBSD / TrueNAS et NAS** surveillés en SSH, sans rien installer dessus : processeur, mémoire, disques, réseau, latence.
- **Hébergements mutualisés cPanel** (O2Switch…) : espace disque, bande passante, bases de données.
- **Docker, sites web et certificats SSL**, **santé des disques** (SMART, RAID) et **machines Windows ComfyUI**.
- **Historique de 24 heures conservé** après fermeture de l'app, avec une ligne grise sur les périodes non mesurées.
- **Barre des menus, alertes** par notification et tableau de bord personnalisable.
