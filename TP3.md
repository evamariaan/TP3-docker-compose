# TP3 — Multi-services avec Docker Compose

- **Cours :** Introduction au Cloud — Séance 4
- **Étudiante :** POKOU Eva Maria Andrès N'Dri
- **Superviseur :** Docteur BAKAYOKO Ibrahima
- **Environnement :** Windows + VirtualBox, VM `ubuntu-srv` (Ubuntu Server), Docker Compose

---

## Sommaire

1. [Partie 0 — Préparer la VM](#partie-0--préparer-la-vm)
2. [Partie 1 — Décrire et lancer l'application](#partie-1--décrire-et-lancer-lapplication)
3. [Partie 2 — Vérifier la persistance](#partie-2--vérifier-la-persistance)
4. [Partie 3 — Brancher l'API sur la base et le stockage](#partie-3--brancher-lapi-sur-la-base-et-le-stockage)
5. [Partie 4 — Sortir les secrets et nettoyer](#partie-4--sortir-les-secrets-et-nettoyer)

---

## Partie 0 — Préparer la VM

### 0.1 Mémoire et redirections de ports (PowerShell, hôte Windows)

```powershell
$env:Path += ";C:\Program Files\Oracle\VirtualBox"
VBoxManage controlvm ubuntu-srv acpipowerbutton
VBoxManage modifyvm ubuntu-srv --memory 3072
VBoxManage modifyvm ubuntu-srv --natpf1 "minio,tcp,127.0.0.1,9001,,9001"
VBoxManage modifyvm ubuntu-srv --natpf1 "api,tcp,127.0.0.1,5000,,5000"
VBoxManage startvm ubuntu-srv --type headless
ssh -p 2222 etudiant@127.0.0.1
```

**Résultat obtenu :** la VM est éteinte puis reconfigurée avec 3072 Mo de mémoire. Les redirections de ports 9001 (console MinIO) et 5000 (API) existaient déjà : VirtualBox répond « A NAT rule of this name already exists », ce qui est normal et sans conséquence. Après le redémarrage, les premières connexions SSH sont refusées car la VM n'a pas fini de démarrer ; la connexion aboutit quelques instants plus tard.

### 0.2 Nettoyage et images (VM)

```bash
docker rm -f $(docker ps -aq) 2>/dev/null
mkdir -p ~/tp3 && cp -r ~/api ~/tp3/api && cd ~/tp3
docker pull postgres:17
docker pull cgr.dev/chainguard/minio:latest
```

**Résultat obtenu :** les anciens conteneurs sont supprimés, le dossier de travail `~/tp3` contient une copie de mon API, et les images `postgres:17` et `cgr.dev/chainguard/minio:latest` sont présentes sur la VM.

---

## Partie 1 — Décrire et lancer l'application

### 1.1 Fichier `docker-compose.yml`

Le fichier décrit trois services : `api` (mon application), `db` (PostgreSQL 17) et `minio` (stockage d'objets compatible S3), plus deux volumes `db-data` et `minio-data`. Il est fourni dans le dépôt.

```bash
docker compose config -q
```

**Résultat obtenu :** `docker compose config -q` n'affiche aucun message donc le fichier est valide.

### 1.2 Construire et démarrer

```bash
docker compose up -d --build
docker compose ps
docker compose logs --tail 5 minio
curl -s http://localhost:5000
```

![Partie 1 — build et démarrage](captures/p1-2-up-build.png)

![Partie 1 — état des conteneurs et réponse de l'API](captures/p1-2-ps-logs-curl.png)

**Résultat obtenu :** Docker construit l'image de l'API (environ 175 secondes lors de ce premier lancement, surtout à cause du téléchargement de l'image Python), crée le réseau et les deux volumes, puis démarre les trois conteneurs : MinIO d'abord, la base (qui passe à l'état `healthy`), puis l'API. `docker compose ps` montre les trois services `Up`, la base étant `healthy`. L'API répond `{"conteneur":"2f704b47b888","groupe":"POKOU-EVA","message":"API fil rouge"}` et les journaux de MinIO ne contiennent aucune erreur.

### 1.3 Réseau et résolution des noms

```bash
docker network ls | grep tp3
docker network inspect tp3_default --format '{{range .Containers}}{{.Name}} {{.IPv4Address}}{{"\n"}}{{end}}'
docker compose exec api python -c "import socket; print(socket.gethostbyname('db'), socket.gethostbyname('minio'))"
nc -zv localhost 5432
```

![Partie 1 — réseau tp3_default, adresses IP et test du port 5432](captures/p1-3-reseau.png)

**Résultat obtenu :** Compose a créé le réseau privé `tp3_default` (de type `bridge`). Les trois services y ont une adresse : `tp3-minio-1` 172.18.0.2, `tp3-db-1` 172.18.0.3 et `tp3-api-1` 172.18.0.4. Depuis l'API, le nom `db` se résout en 172.18.0.3 et `minio` en 172.18.0.2. Le test `nc` sur le port 5432 depuis la VM est refusé (`Connection refused`).

### 1.4 Base de données et console MinIO

```bash
docker compose exec db psql -U app -d app -c "SELECT version();"
```

![Partie 1 — version de PostgreSQL](captures/p1-4-psql-version.png)

![Partie 1 — console MinIO (http://127.0.0.1:9001)](captures/p1-4-console-minio.png)

**Résultat obtenu :** la base répond : PostgreSQL 17.12. La console MinIO s'ouvre à l'adresse `http://127.0.0.1:9001` ; elle est vide (« Create a Bucket »), car aucun fichier n'a encore été déposé.

### Réponses aux questions — Partie 1

**Q1. Quels sont les noms des trois conteneurs créés ? D'où vient le préfixe `tp3` ?**

> Les noms des trois conteneurs créés sont :
> - `tp3-api-1`
> - `tp3-db-1`
> - `tp3-minio-1`
>
> Le préfixe `tp3` est le nom du projet Compose : par défaut, Docker Compose prend le nom du dossier qui contient le fichier `docker-compose.yml`, ici `~/tp3`.

**Q2. Quelles adresses IP ont les trois services sur le réseau `tp3_default` ? À quelle adresse le nom `db` se résout-il depuis l'API ?**

> Sur le réseau `tp3_default`, `tp3-minio-1` a l'adresse 172.18.0.2, `tp3-db-1` a l'adresse 172.18.0.3 et `tp3-api-1` a l'adresse 172.18.0.4.
> Depuis l'API, le nom `db` se résout en 172.18.0.3.

**Q3. Le port 5432 est-il joignable depuis la VM (`nc`) ? Pourquoi ? Est-ce un bon choix de sécurité ? Lien avec les sous-réseaux privés du cloud.**

> Non, le port 5432 n'est pas joignable depuis la VM : `nc` répond « Connection refused ».
> C'est parce que, dans le fichier Compose, le service `db` n'a pas de ligne `ports` : le port n'est donc pas publié vers l'extérieur et seuls les conteneurs du même réseau privé peuvent communiquer avec la base.
> Oui, c'est un bon choix de sécurité, car une base de données ne doit pas être exposée.
> C'est le même principe qu'un sous-réseau privé dans le cloud : on y place la base sans accès depuis Internet, et on ne met en sous-réseau public que ce qui doit être exposé.

**Q4. À quoi servent le `healthcheck` de `db` et la condition `service_healthy` dans `depends_on` ? Que pourrait-il se passer sans eux ?**

> Le `healthcheck` teste régulièrement si PostgreSQL est prêt à répondre, et la condition `service_healthy` dit à l'API d'attendre que le service `db` soit prêt avant de démarrer.
> Sans eux, l'API démarrerait dès que le conteneur de la base est lancé, ne trouverait pas la base et planterait.

---

## Partie 2 — Vérifier la persistance

### 2.1 Créer une table de test

```bash
docker compose exec db psql -U app -d app -c "CREATE TABLE test (msg TEXT); INSERT INTO test VALUES ('bonjour TP3');"
docker compose exec db psql -U app -d app -c "SELECT * FROM test;"
```

![Partie 2 — création de la table et lecture](captures/p2-1-table-test.png)

**Résultat obtenu :** la table `test` est créée (`CREATE TABLE`), une ligne est insérée (`INSERT 0 1`) et `SELECT` la renvoie : `bonjour TP3`.

### 2.2 `down` sans les volumes, puis relance

```bash
docker compose down
docker compose ps -a
docker volume ls | grep tp3
docker compose up -d
docker compose exec db psql -U app -d app -c "SELECT * FROM test;"
```

![Partie 2 — down, volumes conservés](captures/p2-2-down.png)

![Partie 2 — relance et relecture de la table](captures/p2-2-up-select.png)

**Résultat obtenu :** `docker compose down` supprime les trois conteneurs et le réseau. `docker compose ps -a` ne liste plus aucun conteneur, mais les volumes `tp3_db-data` et `tp3_minio-data` sont toujours là. Après `docker compose up -d`, la ligne `bonjour TP3` est toujours présente : les données sont dans le volume, pas dans le conteneur.

### 2.3 Où Docker range le volume

```bash
docker volume inspect tp3_db-data --format '{{.Mountpoint}}'
sudo du -sh $(docker volume inspect tp3_db-data --format '{{.Mountpoint}}')
docker system df -v | grep tp3
```

![Partie 2 — emplacement et taille du volume](captures/p2-3-volume.png)

**Résultat obtenu :** le volume `tp3_db-data` est un dossier de la VM : `/var/lib/docker/volumes/tp3_db-data/_data`. Il occupe 46 Mo (48,04 Mo d'après `docker system df`). Le volume de MinIO, `tp3_minio-data`, ne pèse que 22,84 ko car il est encore presque vide, et l'image `tp3-api` fait 198 Mo.

### 2.4 `down -v`, puis relecture

```bash
docker compose down -v
docker compose up -d
docker compose exec db psql -U app -d app -c "SELECT * FROM test;"
```

![Partie 2 — down -v et erreur « relation test does not exist »](captures/p2-4-down-v.png)

**Résultat obtenu :** `docker compose down -v` supprime les conteneurs, le réseau et aussi les deux volumes. Après `up -d`, les volumes sont recréés vides et la requête échoue : `ERROR: relation "test" does not exist`. Les données ont été perdues.

### Réponses aux questions — Partie 2

**Q1. Tableau : pour `down` puis `down -v`, qu'est-il arrivé aux conteneurs, au réseau, aux volumes et à la ligne `bonjour TP3` ?**

> | Commande | Conteneurs | Réseau | Volumes | Ligne `bonjour TP3` |
> | --- | --- | --- | --- | --- |
> | `docker compose down` | supprimés | supprimé | conservés | conservée |
> | `docker compose down -v` | supprimés | supprimé | supprimés | perdue |

**Q2. Où se trouvent physiquement les données de PostgreSQL ? Quel est l'équivalent cloud d'un volume attaché à un serveur ?**

> Les données sont dans le volume `tp3_db-data`, un dossier sur le disque de la VM : `/var/lib/docker/volumes/tp3_db-data/_data`. Il occupe environ 46 Mo.
> L'équivalent dans le cloud d'un volume attaché à un serveur est le stockage bloc : un disque virtuel qu'on attache à une machine et qui survit si on supprime la machine, par exemple AWS EBS.

**Q3. Pourquoi ne faut-il jamais lancer `down -v` sur un serveur de production sans sauvegarde ?**

> Parce que `down -v` supprime définitivement les volumes, donc toutes les données. Or, en production, les données sont capitales : une erreur de frappe peut détruire tout ce que possède l'entreprise. Il faut donc une sauvegarde ailleurs avant.

---

## Partie 3 — Brancher l'API sur la base et le stockage

### 3.1 Nouvelles dépendances et nouveau code

Les fichiers `api/requirements.txt` (Flask, psycopg, boto3) et `api/app.py` (version 2.0 de l'API) sont fournis dans le dépôt.

> **Remarque :** les fichiers fournis pour le TP utilisent la variable `BINOME` (dans `docker-compose.yml`, `BINOME: "NOM1-NOM2"`, et dans `app.py`, `binome=os.environ.get("BINOME", "inconnu")`). Comme dans le TP2 mon application utilisait déjà la variable `GROUPE`, mais que ce TP est individuel, j'ai gardé `GROUPE` : dans mon `docker-compose.yml` la variable s'appelle `GROUPE` (valeur : mon nom, `POKOU-EVA`), et j'ai modifié la ligne correspondante de `app.py`, qui est devenue `groupe=os.environ.get("GROUPE", "inconnu")`. La réponse de l'API affiche donc le champ `groupe` au lieu de `binome`. Le reste du code est inchangé.

**Résultat obtenu :** l'API passe en version 2.0 : elle sait maintenant recevoir des fichiers, les ranger dans MinIO et noter leur description dans PostgreSQL.

### 3.2 Reconstruire l'API et vérifier

```bash
docker compose up -d --build api
docker compose logs api | head -n 5
curl -s http://localhost:5000
curl -s http://localhost:5000/sante
```

![Partie 3 — reconstruction de l'API](captures/p3-2-build-api.png)

![Partie 3 — journal, version 2.0 et /sante](captures/p3-2-logs-sante.png)

**Résultat obtenu :** Docker reconstruit uniquement l'image de l'API (environ 620 secondes, dont 383 pour installer les bibliothèques Python avec `pip`) et ne touche ni à la base ni à MinIO. Le journal affiche « Base et stockage prêts » : l'API a créé la table `fichiers` et le bucket `fichiers`. L'API répond avec `"version":"2.0"` et mon nom, et `/sante` renvoie `{"base":"ok","stockage":"ok"}`.

### 3.3 Déposer, lister et lire des fichiers

```bash
echo "Relevé de notes fictif" > releve.txt
curl -s -F "fichier=@releve.txt" http://localhost:5000/fichiers
curl -s -F "fichier=@/etc/hostname" http://localhost:5000/fichiers
curl -s http://localhost:5000/fichiers
curl -s http://localhost:5000/fichiers/1
curl -s -F "autre=@releve.txt" http://localhost:5000/fichiers
```

![Partie 3 — dépôt, liste, lecture et erreur volontaire](captures/p3-3-curl-fichiers.png)

**Résultat obtenu :** deux fichiers sont déposés : `releve.txt` (id 1, 24 octets) et `hostname` (id 2, 11 octets). La liste `/fichiers` les renvoie avec leur date de dépôt, et `/fichiers/1` rend le contenu « Relevé de notes fictif ». En envoyant le fichier dans un champ nommé `autre` au lieu de `fichier`, l'API refuse avec `{"erreur":"champ 'fichier' manquant"}`.

### 3.4 Vérification des deux côtés

```bash
docker compose exec db psql -U app -d app -c "SELECT id, nom, cle, taille FROM fichiers;"
```

![Partie 3 — lignes dans PostgreSQL](captures/p3-4-postgres-fichiers.png)

![Partie 3 — objets dans le bucket `fichiers` de la console MinIO (4 objets)](captures/p3-4-minio-bucket.png)

![Partie 3 — bucket `fichiers` après suppression de la copie en double (3 objets)](captures/p3-4-minio-bucket-apres-suppression.png)

**Résultat obtenu :** PostgreSQL contient la description de chaque fichier (id, nom, clé, taille) et MinIO contient les fichiers eux-mêmes ; la clé fait le lien entre les deux. La capture de la base a été prise avant le dépôt de l'image (2 lignes). La première capture de MinIO a été prise après : elle montre 4 objets, soit `releve.txt`, `hostname` et deux copies de l'image, car l'image avait été déposée deux fois. J'ai ensuite supprimé la copie en double (la ligne dans PostgreSQL et l'objet dans MinIO) : la seconde capture montre les 3 objets restants.

### 3.5 Image déposée depuis Windows

```powershell
curl.exe -F "fichier=@C:\Users\HP\Downloads\télécharger (3).jpg" http://127.0.0.1:5000/fichiers
```

Puis ouverture de `http://127.0.0.1:5000/fichiers/<id>` dans le navigateur.

![Partie 3 — dépôt de l'image depuis PowerShell](captures/p3-5-depot-image.png)

![Partie 3 — image affichée dans le navigateur](captures/p3-5-image-navigateur.png)

**Résultat obtenu :** l'image est envoyée depuis PowerShell (`curl.exe`) et l'API répond avec l'id 4 et la taille 24 715 octets ; le nom accentué apparaît en code Unicode (`t\u00e9l\u00e9charger` pour `télécharger`). Cette image avait déjà été déposée une première fois (id 3). Elle s'affiche dans le navigateur à l'adresse `http://127.0.0.1:5000/fichiers/3` : elle est lue dans MinIO puis renvoyée par l'API.

### Réponses aux questions — Partie 3

**Q1. Pourquoi l'API ajoute-t-elle un identifiant aléatoire (`uuid4`) devant le nom du fichier pour construire la clé ? Que se passerait-il si deux étudiants déposaient chacun un fichier `photo.jpg` ?**

> Parce que l'identifiant aléatoire rend chaque clé unique.
> Sans lui, deux étudiants qui déposent `photo.jpg` auraient la même clé, et le deuxième fichier écraserait le premier.
> Preuve : j'ai déposé deux fois la même image, et chaque dépôt a reçu une clé différente. La copie en double a ensuite été supprimée.

**Q2. Que trouve-t-on dans PostgreSQL et que trouve-t-on dans MinIO pour un même fichier ? Pourquoi ne pas stocker directement le fichier dans la base ?**

> Dans PostgreSQL, la base ne garde que la fiche du fichier (son nom, sa taille et sa date), et MinIO garde le fichier lui-même.
> On ne stocke pas les fichiers dans la base car cela la ralentirait : MinIO est fait pour stocker les fichiers.

**Q3. Dans le code, quelles lignes faudrait-il changer pour utiliser Amazon S3 au lieu de MinIO ? Et dans le fichier Compose ?**

> Dans le code, il suffit d'enlever la ligne `endpoint_url`, qui désigne MinIO : l'API parle alors à Amazon S3.
> Dans le fichier Compose, on supprime le service `minio` et on met les identifiants AWS dans les variables `S3_...`.

**Q4. L'API attend la base et le stockage au démarrage (fonction `initialiser`). Pourquoi est-ce nécessaire même avec `depends_on` ?**

> `depends_on` s'occupe seulement de l'ordre de démarrage : il dit à l'API d'attendre la base et MinIO avant de démarrer. Or, un service démarré n'est pas forcément prêt à répondre. C'est pourquoi la fonction `initialiser()` réessaie pendant une minute, jusqu'à ce que la base et MinIO répondent.

---

## Partie 4 — Sortir les secrets et nettoyer

### 4.1 Créer `.env` et l'exclure de Git

```bash
cat > .env <<'EOF'
POSTGRES_PASSWORD=app_mdp
MINIO_ROOT_PASSWORD=tp3-secret-123
EOF
chmod 600 .env
echo ".env" >> .gitignore
```

![Partie 4 — création de .env et .gitignore](captures/p4-1-env-gitignore.png)

**Résultat obtenu :** le fichier `.env` contient les deux mots de passe, il est réservé à mon utilisateur (`chmod 600`) et il est ajouté à `.gitignore` pour ne jamais être envoyé sur GitHub.

### 4.2 Remplacer les mots de passe par des références

Dans `docker-compose.yml`, `app_mdp` devient `${POSTGRES_PASSWORD}` (2 endroits) et `tp3-secret-123` devient `${MINIO_ROOT_PASSWORD}` (2 endroits).

```bash
nano docker-compose.yml
grep -n 'PASSWORD\|SECRET\|DATABASE_URL' docker-compose.yml
docker compose config | grep -n 'PASSWORD\|SECRET'
docker compose up -d && curl -s http://localhost:5000/sante
```

![Partie 4 — références `${...}` dans docker-compose.yml, `docker compose config`, relance et /sante](captures/p4-2-grep-config-up-sante.png)

**Résultat obtenu :** dans `docker-compose.yml`, il ne reste plus aucun mot de passe en clair : seules les références `${POSTGRES_PASSWORD}` et `${MINIO_ROOT_PASSWORD}` apparaissent. `docker compose config` affiche les vraies valeurs lues dans `.env`, et après la relance l'API répond toujours `{"base":"ok","stockage":"ok"}`.

### 4.3 Arrêt en gardant les volumes

```bash
docker compose down
docker volume ls | grep tp3
```

![Partie 4 — arrêt et volumes conservés](captures/p4-3-down-volumes.png)

**Résultat obtenu :** `docker compose down` arrête l'application, et les volumes `tp3_db-data` et `tp3_minio-data` sont conservés pour la séance suivante.

### Réponses aux questions — Partie 4

**Q1. Que montre `docker compose config` à la place de `${POSTGRES_PASSWORD}` ? Le secret a-t-il disparu de la machine ou seulement du dépôt Git ?**

> `docker compose config` montre les vrais mots de passe à la place des références `${POSTGRES_PASSWORD}` et `${MINIO_ROOT_PASSWORD}`.
> Non, le secret n'a pas disparu de la machine : il est toujours dans `.env`. Il a seulement quitté le fichier `docker-compose.yml`, pour ne pas être visible sur GitHub.

**Q2. Citez deux solutions plus sûres qu'un fichier `.env` pour gérer des secrets dans le cloud.**

> Deux solutions plus sûres :
> - un gestionnaire de secrets, par exemple AWS Secrets Manager, qui garde les mots de passe chiffrés ;
> - un rôle d'accès (IAM), qui donne à l'application le droit d'entrer sans mot de passe.

---

## Fichiers du dépôt

| Fichier | Rôle |
| --- | --- |
| `README.md` | Présentation du projet et mode d'emploi |
| `TP3.md` | Ce compte rendu |
| `docker-compose.yml` | Description des trois services (sans mots de passe en clair) |
| `.gitignore` | Exclut `.env` du dépôt |
| `api/Dockerfile` | Construction de l'image de l'API |
| `api/.dockerignore` | Fichiers ignorés lors de la construction de l'image |
| `api/app.py` | Code de l'API (version 2.0) |
| `api/requirements.txt` | Dépendances Python |
| `captures/` | Captures d'écran citées dans ce document |

> Le fichier `.env` n'est volontairement **pas** dans le dépôt.
