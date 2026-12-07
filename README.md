# TP3 — L'application multi-services avec Docker Compose

- **Cours :** Introduction au Cloud — Séance 4
- **Étudiante :** POKOU Eva Maria Andrès N'Dri
- **Superviseur :** Docteur BAKAYOKO Ibrahima

Ce dépôt contient mon rendu du TP3. Il est réalisé **individuellement**.

## Objectif du TP
Dans la VM `ubuntu-srv`, décrire et lancer avec Docker Compose une petite application composée de trois services :

- `api` : une API Flask qui reçoit des fichiers ;
- `db` : une base PostgreSQL qui garde la description de chaque fichier (nom, taille, date) ;
- `minio` : un stockage d'objets compatible S3 qui garde les fichiers eux-mêmes.

Le TP est découpé en deux parties :

- **Partie A :** décrire l'API, PostgreSQL et MinIO dans un fichier Compose, lancer l'application, inspecter le réseau et les noms, puis vérifier la persistance des données (`down`, `up`, `down -v`).
- **Partie B :** brancher l'API sur le stockage : un bucket, une route pour envoyer un fichier et l'enregistrement de la clé du fichier en base. J'ai ensuite sorti les mots de passe du fichier Compose dans un fichier `.env`.

Dans le compte rendu `TP3.md`, la partie A correspond aux Parties 1 et 2 (la Partie 0 prépare la VM), et la partie B correspond aux Parties 3 et 4.

## Livrables demandés

| Livrable | Où le trouver dans ce dépôt |
| --- | --- |
| Compte rendu `TP3.md` | [`TP3.md`](TP3.md) (les captures sont dans le dossier [`captures/`](captures/)) |
| `docker-compose.yml` | [`docker-compose.yml`](docker-compose.yml) |
| Code de l'API | dossier [`api/`](api/) : `Dockerfile`, `app.py`, `requirements.txt` |

## Contenu du dépôt

```text
.
├── README.md
├── TP3.md                 compte rendu (commandes, captures, résultats, réponses)
├── docker-compose.yml     les trois services et les deux volumes
├── .gitignore             exclut le fichier .env
├── api/
│   ├── Dockerfile
│   ├── .dockerignore
│   ├── app.py             code de l'API
│   └── requirements.txt   dépendances Python
└── captures/              captures d'écran utilisées dans TP3.md
```

Le fichier `.env` (qui contient les mots de passe) n'est volontairement **pas** dans le dépôt.

## Lancer le projet

**1. Créer le fichier `.env`** à la racine du projet, avec deux mots de passe au choix :

```bash
cat > .env <<'EOF'
POSTGRES_PASSWORD=mot_de_passe_de_la_base
MINIO_ROOT_PASSWORD=mot_de_passe_de_minio
EOF
chmod 600 .env
```

**2. Construire et démarrer les trois services :**

```bash
docker compose up -d --build
```

**3. Vérifier que tout fonctionne :**

```bash
docker compose ps
curl -s http://localhost:5000/sante
```

On doit obtenir `{"base":"ok","stockage":"ok"}`.

Pour arrêter l'application en gardant les données : `docker compose down`.
Attention : `docker compose down -v` supprime aussi les volumes, donc les données.

## Utiliser l'API

| Méthode | Adresse | Rôle |
| --- | --- | --- |
| GET | `/` | message de présentation et version de l'API |
| GET | `/sante` | vérifie que la base et le stockage répondent |
| POST | `/fichiers` | dépose un fichier (champ de formulaire `fichier`) |
| GET | `/fichiers` | liste les fichiers déposés |
| GET | `/fichiers/<id>` | renvoie le contenu d'un fichier |

Exemple :

```bash
curl -s -F "fichier=@releve.txt" http://localhost:5000/fichiers
curl -s http://localhost:5000/fichiers
curl -s http://localhost:5000/fichiers/1
```

La console MinIO est disponible sur `http://localhost:9001` (identifiant `tp3admin`, mot de passe : celui de `MINIO_ROOT_PASSWORD`).

## Remarques

- Le TP utilise la variable `BINOME`. Mais ce travail est individuel, or je m'étais déjà servie de `GROUPE` au TP2, donc j'ai gardé `GROUPE` dans `docker-compose.yml` et dans `app.py`.
- La VM est accessible depuis Windows grâce aux redirections de ports de VirtualBox (SSH 2222, API 5000, console MinIO 9001).
