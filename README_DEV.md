# Calendrier — README_DEV

Application basée sur les invariants standards du template applicatif.

Ce fichier décrit le démarrage local en développement.

---

## Démarrage rapide

Depuis la racine du projet :

```bash
make init
```

Le `Makefile` est la méthode recommandée pour les commandes courantes. Il délègue aux scripts standards du projet, qui restent la source de vérité.

`make init` appelle :

```bash
./scripts/init.sh
```

Ce script lit `.env.template`, respecte le lien `.env` déjà en place, génère ou complète les fichiers d’environnement, valide les invariants et ne démarre les services que si nécessaire.

---

## Commandes courantes

### Aide

```bash
make help
```

### Démarrer les services

```bash
make up
```

### Voir l’état des services

```bash
make ps
```

### Voir les logs

```bash
make logs
```

Ou pour un service précis :

```bash
make logs SERVICE=backend
make logs SERVICE=frontend
make logs SERVICE=db
```

### Redémarrer

```bash
make restart
```

### Reconstruire les images

```bash
make rebuild
```

Ou pour un service précis :

```bash
make rebuild SERVICE=backend
make rebuild SERVICE=frontend
```

Important :

* `make rebuild` reconstruit les images mais ne redémarre pas à lui seul les conteneurs ;
* après un rebuild, utiliser `make up` pour relancer les services avec les nouvelles images ;
* si le backend change, exécuter ensuite `make migrate`.

### Appliquer les migrations

```bash
make migrate
```

Cette cible exécute `python manage.py migrate` dans le service `backend` de l’environnement actif.

### Backup PostgreSQL

```bash
make backup
```

Le backup est écrit dans `./backup/` avec un nom de la forme :

```text
__APP_SLUG___db-YYYYMMDD_HHMMSS.sql.gz
```

### Restaurer un backup PostgreSQL

```bash
make restore
make restore FILE=./backup/__APP_SLUG___db-YYYYMMDD_HHMMSS.sql.gz
```

Comportement :

* le backup le plus récent est utilisé si `FILE` n’est pas fourni ;
* une confirmation interactive est demandée ;
* le schéma `public` est recréé avant import ;
* la restauration remplace les données actuelles de la base active ;
* la commande s’arrête au premier incident PostgreSQL.

### Mise à jour standard de l’application

```bash
make update
```

Séquence exécutée :

1. `make backup`
2. `git pull --ff-only`
3. `make check`
4. `make rebuild`
5. `make up`
6. `make migrate`
7. `make ps`

Prérequis :

* `.env` doit pointer vers le bon environnement avant `make init` ;
* l’arbre Git local doit permettre `git pull --ff-only` ;
* Docker et les services requis doivent être disponibles.

### Arrêter

```bash
make down
```

---

## Environnements

Le projet utilise :

```text
.env.dev
.env.prod
.env.local
.env
```

Rôle des fichiers :

```text
.env.dev      Variables non secrètes pour le développement
.env.prod     Variables non secrètes pour la production
.env.local    Secrets locaux non versionnés
.env          Lien symbolique vers .env.dev ou .env.prod
```

Le fichier `.env.local` ne doit jamais être commité.

---

## Changer d’environnement

### Développement

```bash
make dev
```

### Production

```bash
make prod
```

Le lien symbolique `.env` détermine l’environnement actif utilisé par :

```bash
make up
make rebuild
make migrate
make backup
make restore
make update
```

---

## Génération des environnements

Normalement, cette étape est faite automatiquement par :

```bash
make init
```

En cas de besoin :

```bash
cp .env.template.example .env.template
```

Puis remplir les variables du projet dans `.env.template` :

```bash
APP_NAME=
APP_SLUG=
APP_DEPOT=
APP_NO=
ADMIN_USERNAME=
ADMIN_PASSWORD=
ADMIN_EMAIL=
```

Puis choisir l’environnement actif :

```bash
make dev
# ou
make prod
```

Ensuite :

```bash
./scripts/generate-env.sh
```

`./scripts/generate-env.sh` lit l’identité du projet et les variables `ADMIN_*` de bootstrap depuis `.env.template`, puis régénère `.env.dev` et `.env.prod` et y recalcule notamment :

* `POSTGRES_USER` et `POSTGRES_DB` à partir de `APP_SLUG` ;
* `DEV_DB_PORT`, `DEV_VITE_PORT` et `DEV_API_PORT` à partir de `APP_NO` ;
* `DJANGO_ALLOWED_HOSTS` et `DJANGO_CSRF_TRUSTED_ORIGINS` pour les environnements dev et prod ;
* `VITE_API_BASE` ainsi que les variables de stack non secrètes du template.

Le script crée aussi `.env.local` si nécessaire et ajoute sans écraser les clés manquantes suivantes :

* `ADMIN_USERNAME`, `ADMIN_EMAIL`, `ADMIN_PASSWORD`
* `POSTGRES_PASSWORD`, `DJANGO_SECRET_KEY`
* `CALENDRIER_API_TOKEN`

Pour associer des contacts aux événements, `Calendrier` lit l'application `Contact` via :

```env
CONTACT_API_BASE=
CONTACT_API_TIMEOUT=
CONTACT_API_TOKEN=
```

`CONTACT_API_BASE` et `CONTACT_API_TIMEOUT` sont non secrets. `CONTACT_API_TOKEN` est une copie du token local de l'application hôte `Contact` et doit rester dans `.env.local`.

Les secrets sont générés par :

```bash
./scripts/generate-secrets.sh
```

---

## Validation

Pour vérifier que le projet respecte les invariants :

```bash
make check
```

## Sauvegardes PostgreSQL

- `make backup` crée une archive SQL gzip `backup/${APP_SLUG}_db-YYYYMMDD_HHMMSS.sql.gz`.
- `make pull-prod-db` (développement seulement) récupère la dernière archive conforme et lisible dans `linode:/opt/apps/$APP_SLUG/backup/` via SSH. Il ne lance ni sauvegarde sur Linode ni restauration. Il vérifie gzip, le format et l’empreinte SHA-256; aucune copie différente n’est écrasée.
- `make restore` (développement seulement) demande confirmation. Il sélectionne l’archive récupérée, même si une copie locale plus récente existe; à défaut, il prend la sauvegarde locale valide la plus récente. Un nouveau `make backup` lève cette sélection. `make restore FILE=chemin` sélectionne explicitement un dump de confiance, mode 600. Le remplacement du schéma et l’import s’exécutent dans une transaction PostgreSQL unique. Cette commande n’est pas un outil de restauration de production.

En développement, `backup` est un lien local ignoré par Git vers
`$HOME/.local/state/postgres-backup/$APP_SLUG` (répertoires `postgres-backup` et
application de mode 700, fichiers de mode 600). Vérifier au préalable que ce
stockage est hors de Syncthing, Git et des sauvegardes documentaires, que Restic
ne suit pas le lien, et que l’application de développement ne peut envoyer
ni notifications, ni courriels, ni requêtes vers des services réels. Ne pas
remplacer un ancien dossier `backup/` sans un inventaire et une
préservation vérifiée. Pour un projet neuf dont le chemin `backup` est absent :

```sh
# Remplacer APP_SLUG par l’identifiant canonique du projet.
install -d -m 700 "$HOME/.local/state/postgres-backup" "$HOME/.local/state/postgres-backup/APP_SLUG"
ln -s "$HOME/.local/state/postgres-backup/APP_SLUG" backup
```

Avant un essai sur des données réelles, vérifier `make check` et `make ps`, puis
créer et valider une sauvegarde de la base de développement. Une archive dont
l’enveloppe est valide n’est pas une preuve de restaurabilité : seule une
restauration testée l’établit. Le script n’affiche ni SQL ni données métier.
Les archives historiques non conformes ne sont ni supprimées ni
sélectionnées automatiquement. Pour un `make backup` exécuté en production,
`backup/` doit appartenir à l’utilisateur et être de mode 700.

Tests de la procédure, avec SSH et Docker simulés : `python3 -B tests/test_postgres_backup_commands.py`.
