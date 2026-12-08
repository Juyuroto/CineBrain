<h1 align="center">CineBrain</h1>

<p align="center">
  <img src="./pictures/cinebrain-icon.svg" width="140" alt="Logo CineBrain">
</p>

**CineBrain** combine Jellyfin et un pipeline de recherche et de téléchargement automatisé pour organiser et regarder sa médiathèque personnelle.

<p align="center">
  <img src="./pictures/16.web-ui.png" alt="Marketplace de CineBrain : grille d'affiches de films et de séries avec un bouton Télécharger">
</p>

> [!IMPORTANT]
> **Usage légal uniquement.** CineBrain automatise, il ne fournit aucun contenu. Utilisez-le seulement pour des œuvres que vous avez le droit de télécharger (domaine public, licences libres comme Creative Commons, contenus dont vous avez les droits ou l'autorisation), avec des sources légales et dans le respect du droit d'auteur de votre pays. Vous êtes seul responsable de l'usage que vous en faites.

---

## Pourquoi ce projet ?

- **Recherche simplifiée** : plus besoin de fouiller plusieurs catalogues légaux ni de vérifier la qualité ou la langue.
- **Tout est automatique** : recherche, téléchargement derrière un VPN, rangement des dossiers et transfert vers Jellyfin.
- **Prêt à regarder** : le média apparaît tout seul dans Jellyfin, sur TV, PC ou smartphone.

## Architecture

Deux blocs indépendants :

1. **Serveur Jellyfin** : héberge, indexe et diffuse la médiathèque.
2. **Serveur Download** : cherche, télécharge, puis dépose les fichiers rangés dans le dossier lu par Jellyfin.

```
┌───────────────────────┐        ┌──────────────────────────┐
│   Serveur Download    │ ─────▶│  Serveur Jellyfin        │
│   Recherche +         │ dépôt  │  Indexation + streaming  │
│   téléchargement      │ fichier│                          │
└───────────────────────┘        └──────────────────────────┘
```

Deux façons de déployer :

- **2 machines (recommandé)** : une pour le VPN et les téléchargements, une pour le stockage et Jellyfin. Le réseau VPN est isolé et la lecture reste fluide.
- **1 machine** : tout sur le même serveur, s'il est assez puissant.

---

# Partie 1 — Jellyfin

## Structure des dossiers

Jellyfin a besoin d'une arborescence stricte pour reconnaître séries et films :

```text
/mnt/contenu/
├── Serie/
│   ├── Serie-1/
│   │   ├── Season-1/
│   │   │   └── Ep-1/
│   └── Serie-2/
│       └── Season-1/
│           └── Ep-1/
├── User-1/
│   ├── Movie-1/
│   ├── Movie-2/
└── User-2/
    ├── Movie-1/
    └── Movie-2/
```

## 1. Préparation de la machine Debian

- **Disque système** : 20 à 30 Go suffisent.
- **vCPU et RAM** : selon le nombre de lectures simultanées.
- **Stockage des médias** : monté à part (étape suivante).

## 2. Montage du stockage média

`/mnt/contenu` doit se trouver sur le stockage dédié (disque secondaire ou partage NFS/TrueNAS), pas sur le disque système.

```bash
sudo mkdir -p /mnt/contenu
```

## 3. Installation de Jellyfin via Docker

```bash
mkdir -p /opt/jellyfin
cd /opt/jellyfin
nano docker-compose.yml
```

```yaml
services:
  jellyfin:
    image: jellyfin/jellyfin
    container_name: jellyfin
    network_mode: host
    volumes:
      - /opt/jellyfin/config:/config
      - /opt/jellyfin/cache:/cache
      - /mnt/contenu:/data/movies
    restart: unless-stopped
```

```bash
docker compose up --build -d
```

## 4. Premier accès et assistant de configuration

Ouvrir `http://IP_DE_LA_MACHINE:8096` et suivre l'assistant : nom du serveur, langue, compte administrateur, puis bibliothèques (`/mnt/contenu/Serie` et les dossiers `User-X`).

| Langue + Nom | Compte admin |
|---|---|
| ![Choix de la langue](./pictures/1.name-langue.png) | ![Création du compte admin](./pictures/2.setup-admin.png) |

| Préférence des metadatas | Accès distant |
|---|---|
| ![Ajout des bibliothèques](./pictures/3.metadata.png) | ![Résumé de l'assistant](./pictures/4.finish.png) |

## 5. Login + Config

Se connecter avec le compte **root** créé précédemment, puis cliquer sur l'icône du profil (en haut à droite) → **Dashboard**.

![Accès au Dashboard](./pictures/5.dashboard.png)

## 6. Configuration des bibliothèques

Pour chaque dossier ajouté, choisir le bon type de contenu (Séries ou Films) : Jellyfin en déduit les affiches, les résumés et les épisodes.

![Ajout d'une bibliothèque](./pictures/6.add-library.png)

## 7. Ajout d'une bibliothèque

Chaque utilisateur a sa propre bibliothèque, invisible des autres. Créer d'abord son dossier sur le serveur, puis l'ajouter comme bibliothèque dans Jellyfin :

```bash
mkdir -p /mnt/contenu/user_1
```

| Lib user_1 | Dossier user_1 |
|---|---|
| ![Bibliothèque de user_1](./pictures/7.lib-user_1.png) | ![Dossier de user_1](./pictures/8.folder-user_1.png) |

## 8. Création des comptes utilisateurs

Créer un compte par utilisateur (`User-1`, `User-2`...) dans **Tableau de bord → Utilisateurs** et ne cocher que sa bibliothèque dans **libraries**. Ne JAMAIS activer **Enable access all libraries**.

![Gestion des utilisateurs](./pictures/9.create-user.png)

## 9. Clé API pour CineBrain

Avec une clé API, les médias téléchargés apparaissent dans Jellyfin sans analyse manuelle des bibliothèques :

1. **Tableau de bord** → **Clés API** → **+**
2. Donner un nom (ex. `CineBrain`) puis valider
3. Copier la clé : elle ira dans `JELLYFIN_API_KEY` du `.env` du serveur Download (Partie 2)

## 10. Vérification finale

- Lire un fichier test depuis un navigateur.
- Lire depuis l'app mobile ou TV Jellyfin.
- Si le transcodage est activé, le tester sur un appareil qui ne lit pas le format source.

---

# Partie 2 — Téléchargement

Sur la seconde machine (**Serveur Download**) : le VPN (Gluetun), les indexeurs (Prowlarr), le client de téléchargement (qBittorrent) et le backend CineBrain.

## 1. Prérequis

- **Docker** et **Docker Compose**
- **Un compte VPN Mullvad** (clé WireGuard)
- **Un accès SSH par clé** vers le serveur Jellyfin, pour le transfert des fichiers :

```bash
# Sur le serveur Download
ssh-keygen -t ed25519 -C "cinebrain"
ssh-copy-id -i ~/.ssh/id_ed25519.pub UTILISATEUR@IP_SERVEUR_JELLYFIN
```

## 2. Installation

Tout le code est dans les images Docker : il suffit de **deux fichiers** et d'un dossier `config/`.

```text
/opt/cinebrain/
├── docker-compose.yml       # Stack complète des conteneurs
├── .env                     # Vos réglages (VPN, identifiants, serveur Jellyfin)
└── config/
    └── temp_downloads/
        ├── User-1/          # Un dossier par utilisateur
        └── User-2/
```

Le reste de `config/` (`qbittorrent/`, `prowlarr/`, `catalogue.json`) est créé au premier démarrage.

### Récupérer les fichiers

```bash
mkdir -p /opt/cinebrain && cd /opt/cinebrain
curl -O https://raw.githubusercontent.com/Juyuroto/CineBrain/main/IA/docker-compose.yml
curl -o .env https://raw.githubusercontent.com/Juyuroto/CineBrain/main/IA/.env.example
```

### Créer les dossiers utilisateurs

Chaque dossier de `config/temp_downloads/` devient un utilisateur de l'interface. Ses médias arrivent dans `DIR_JELLYFIN/<utilisateur>/` sur le serveur Jellyfin : reprenez les noms de dossiers de la Partie 1.

```bash
mkdir -p config/temp_downloads/User-1 config/temp_downloads/User-2
chown -R 1000:1000 config/temp_downloads   # PUID/PGID de qBittorrent dans le compose
```

### Remplir le `.env`

```bash
nano .env
```

| Variable | Rôle |
| --- | --- |
| `WIREGUARD_PRIVATE_KEY`, `WIREGUARD_ADDRESSES`, `SERVER_CITIES` | Connexion au VPN Mullvad (valeurs du fichier WireGuard fourni par Mullvad) |
| `LAN_SUBNET` | Votre réseau local (ex. `192.168.1.0/24`), pour que le backend joigne le serveur Jellyfin malgré le VPN |
| `TZ` | Fuseau horaire (`Europe/Zurich` par défaut) |
| `Frontend_Port` | Port de l'interface web (`3000` par défaut) |
| `QBIT_USER`, `QBIT_PASS` | Identifiants de qBittorrent, appliqués automatiquement (6 caractères minimum) |
| `TMDB_API_KEY` | Clé API TMDB, gratuite (voir [Obtenir la clé API TMDB](#obtenir-la-clé-api-tmdb)) : affiches et titres officiels |
| `PROWLARR_API_KEY` | Clé API de Prowlarr, à renseigner après l'étape 4 |
| `JELLYFIN_HOST`, `JELLYFIN_USER` | IP du serveur Jellyfin et utilisateur SSH du transfert |
| `JELLYFIN_API_KEY` | Clé API Jellyfin (Partie 1, étape 9) : bibliothèques mises à jour après chaque transfert |
| `DIR_JELLYFIN` | Dossier des bibliothèques sur le serveur Jellyfin (ex. `/mnt/contenu`) |

### Obtenir la clé API TMDB

TMDB est une base de données de films et séries. CineBrain y prend les affiches, les titres officiels et la liste des œuvres à chercher sur vos indexeurs. La clé est gratuite :

1. Créer un compte sur [themoviedb.org](https://www.themoviedb.org/signup) et valider l'e-mail.
2. Aller sur [themoviedb.org/settings/api](https://www.themoviedb.org/settings/api), cliquer sur **Create**, choisir l'usage **Developer** et remplir le formulaire (usage personnel, non commercial).
3. Copier la **clé d'API** ou le **jeton d'accès en lecture** (les deux fonctionnent) dans `TMDB_API_KEY` du `.env`.

Sans clé, CineBrain fonctionne quand même, mais sans affiches, avec des titres tirés des noms de fichiers et un catalogue moins fourni.

### Démarrer la stack

```bash
docker compose up -d
```

### Mettre à jour CineBrain

```bash
docker compose pull
docker compose up -d
```

## 3. Fonctionnement du pipeline automatisé

Le backend enchaîne les étapes suivantes :

```text
[ Demande Utilisateur ]
         │
         ▼
[ TMDB ] ─────────────────▶ Titre corrigé, titre original, année
         │
         ▼
[ Prowlarr / VPN ] ───────▶ Recherche du meilleur fichier dans les sources légales configurées
         │
         ▼
[ qBittorrent ] ──────────▶ Téléchargement dans /downloads/User-X/
         │
         ▼
[ Backend ] ─▶ Nettoyage des metadatas & normalisation du nom
         │
         ▼
[ Transfert SCP ] ────────▶ Copie sécurisée vers Serveur Jellyfin (/mnt/contenu/...)
```

Règles appliquées à la livraison :

- **Type** : séries (S01E01, Saison 1) et films reconnus automatiquement.
- **Nom** : tags superflus retirés (1080p, WEB-DL, x264, nom de site), extension et année conservées.
- **Bonus** : les fichiers bonus d'un film (Featurettes, Storyboards) gardent leur nom.
- **Livraison** : dossier cible créé par SSH, puis copie par `scp`.

## 4. Configuration Prowlarr

### Connexion et clé API

Ouvrir http://IP_SERVEUR_DOWNLOAD:9696 :

1. Créer l'utilisateur commun.

![Création du user](./pictures/10.auth-prowlarr.png)

2. Dans **Settings** → **General**, copier la **clé API**.

![Clé API de Prowlarr](./pictures/11.api-key.png)

3. La coller dans `PROWLARR_API_KEY` du `.env`, puis relancer la stack :

```bash
docker compose up -d
```

### Ajouter des indexers de recherche

1. Dans **Settings** → **Indexers**, ajouter les catégories de recherche (Films & Séries).

![Ajout des catégories](./pictures/12.add-indexers.png)

2. Dans **Indexers** → **Add Indexer**, ajouter **uniquement des sources légales**, par exemple **Internet Archive** (domaine public et licences libres). N'ajoutez jamais d'indexeur qui diffuse des œuvres protégées sans l'autorisation des ayants droit.

![Ajout d'un indexer](./pictures/13.add.website.png)

## 5. qBittorrent

**Rien à configurer.** L'identifiant et le mot de passe sont ceux de `QBIT_USER` et `QBIT_PASS` du `.env`, appliqués à chaque démarrage. Pour changer le mot de passe, modifiez `QBIT_PASS` puis relancez `docker compose up -d`.

L'interface de qBittorrent est sur http://IP_SERVEUR_DOWNLOAD:8080 :

![Connexion à qBittorrent](./pictures/14.auth-qbit.png)

## 6. Ajouter et profiter de vos médias

### L'interface WebUI de CineBrain

Ouvrez http://IP_SERVEUR_DOWNLOAD:3000. Le menu de gauche donne accès au **Marketplace**, aux **Téléchargements**, aux **Filtres de recherche** et aux **Logs**.

![Marketplace de CineBrain : menu à gauche, grille d'affiches, indicateur VPN en haut à droite](./pictures/16.web-ui.png)

- **Marketplace** : les films et séries présents sur vos indexeurs, avec affiche et titre officiel. Le catalogue se construit en arrière-plan (plusieurs dizaines de minutes la première fois) et il est enregistré dans `config/catalogue.json` : il est repris tel quel après un redémarrage ou une mise à jour.
- **Onglets et langue** : **Tous / Films / Séries** filtrent la grille ; le sélecteur (FR, VO, EN) ne garde que les titres disponibles dans cette langue. Une série n'a qu'une carte, avec son nombre de saisons disponibles.
- **VPN** : en haut à droite, pastille **verte** si le tunnel est connecté, **rouge** s'il est coupé (IP et pays au survol). VPN coupé, CineBrain suspend tout sans rien perdre, puis reprend seul à son retour.

**Trouver un titre.** Le champ **Filtrer les titres** filtre aussitôt la grille. Si le titre n'y est pas, CineBrain le cherche tout seul sur vos indexeurs 1,5 seconde après votre dernière frappe (3 caractères minimum) et l'ajoute à la grille. Une seule recherche tourne à la fois.

![Recherche automatique d'un titre absent du catalogue](./pictures/21.search.png)

**Télécharger.** Rien n'est téléchargé tout seul. Cliquez sur **Télécharger**, choisissez l'utilisateur (et la saison pour une série) : CineBrain prend la meilleure version et la range dans la bibliothèque Jellyfin de cet utilisateur.

![Fenêtre Télécharger : choix de la saison et de l'utilisateur](./pictures/20.download.png)

### Suivi des téléchargements

La page **Téléchargements** suit en temps réel les torrents de qBittorrent : progression, taille, vitesse, temps restant, avec un résumé et un filtre par état (en cours, terminés, erreurs).

![Suivi des téléchargements](./pictures/19.downloads.png)

### Filtres de recherche

**Filtres de recherche** impose une qualité (720p, 1080p ou 4K) et une taille maximale par film à tout le Marketplace. Champs vides = aucune limite ; la taille ne s'applique pas aux séries.

![Filtres de recherche : qualité et taille maximale par film](./pictures/22.filters.png)

### Logs du backend

**Logs** affiche les logs du backend en direct, filtrables par niveau (Info, Avertissements, Erreurs) : recherche, ajout dans qBittorrent, transfert vers Jellyfin.

![Logs du backend en direct](./pictures/23.logs.png)

> Les captures utilisent des données d'exemple. Affiches : Wikimedia Commons (domaine public), sauf *Big Buck Bunny* et *Sintel*, © Blender Foundation, CC BY 3.0.

## C'est prêt !

Une fois le téléchargement terminé, le fichier apparaît tout seul dans Jellyfin. Bonne séance !
