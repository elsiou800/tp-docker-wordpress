[readme_tp_docker_wordpress.md](https://github.com/user-attachments/files/36549254/readme_tp_docker_wordpress.md)

# TP Docker — Déploiement WordPress, MySQL & phpMyAdmin

> **Cours :** Conteneurisation (EPSI)  
> **Dépôt GitHub :** [elsiou800/tp-docker-wordpress](https://github.com/elsiou800/tp-docker-wordpress)

Ce projet documente la mise en place progressive d'une architecture web complète (**WordPress + MySQL 8.4 + phpMyAdmin**) avec Docker sous **Ubuntu (WSL 2)**, depuis le déploiement manuel en ligne de commande jusqu'à l'orchestration complète avec **Docker Compose**.

---

## 🛠️ Environnement technique

* **Système hôte :** Windows 10/11 avec **WSL 2** (distribution **Ubuntu**)
* **Moteur de conteneurs :** Docker Engine (installé via `get.docker.com`) et Docker Compose v2
* **Versioning :** Git & GitHub (authentification HTTPS par *Personal Access Token*)
* **Images utilisées :**
  * `mysql:8.4`
  * `wordpress:latest` (Niveau 1), puis image personnalisée `mon-wordpress:1.0` basée sur `wordpress:6-apache` (Niveaux 2 et 3)
  * `phpmyadmin:5` (Niveau 3)

---

## 📁 Structure du dépôt

```text
tp-docker-wordpress/
├── .gitignore            # Exclut le fichier .env du suivi Git
├── Dockerfile            # Image WordPress personnalisée avec HEALTHCHECK
├── docker-compose.yml    # Orchestration des services db, web et phpmyadmin
├── README.md             # Documentation complète du TP
└── screenshots/          # Captures d'écran de chaque étape et erreur
```

> **Sécurité :** le fichier `.env` contenant les mots de passe n'est **pas** versionné sur GitHub grâce au `.gitignore`.

---

## 🟢 Niveau 1 (Novice) — Déploiement CLI & Persistance des données

Objectif : déployer WordPress et MySQL manuellement avec `docker run`, les relier sur un réseau bridge dédié (`wp-network`), puis prouver que les données survivent à la suppression des conteneurs grâce aux volumes nommés (`dbdata` et `wpdata`).

### 1. Démarrage de Docker

```bash
sudo service docker start && docker ps
```

![Démarrage du service Docker et vérification avec docker ps](screenshots/01-demarrage-docker-ps.png)

### 2. Création du réseau et du volume MySQL

```bash
docker network create wp-network
docker volume create dbdata
```

![Création du réseau wp-network](screenshots/02-creation-reseau-wp-network.png)
![Création du volume dbdata](screenshots/03-creation-volume-dbdata.png)

### 3. Lancement du conteneur MySQL (`db`)

```bash
docker run -d \
  --name db \
  --network wp-network \
  -v dbdata:/var/lib/mysql \
  -e MYSQL_ROOT_PASSWORD=root123 \
  -e MYSQL_DATABASE=wordpress \
  -e MYSQL_USER=wp \
  -e MYSQL_PASSWORD=pass123 \
  mysql:8.4
```

![Lancement du conteneur MySQL](screenshots/04-lancement-conteneur-mysql.png)

Vérification que `db` est actif :

```bash
docker ps
```

![Vérification docker ps pour MySQL](screenshots/05-verification-docker-ps-mysql.png)

### 4. Création du volume WordPress et lancement de `web`

```bash
docker volume create wpdata

docker run -d \
  --name web \
  --network wp-network \
  -v wpdata:/var/www/html \
  -p 3000:80 \
  -e WORDPRESS_DB_HOST=db:3306 \
  -e WORDPRESS_DB_USER=wp \
  -e WORDPRESS_DB_PASSWORD=pass123 \
  -e WORDPRESS_DB_NAME=wordpress \
  wordpress
```

![Création du volume wpdata](screenshots/06-creation-volume-wpdata.png)
![Lancement du conteneur WordPress](screenshots/07-lancement-conteneur-wordpress.png)
![Vérification docker ps avec web et db](screenshots/08-verification-docker-ps-web-db.png)

### 5. Installation de WordPress et publication d'un article

Accessible sur `http://localhost:3000` :

![Choix de la langue à l'installation de WordPress](screenshots/09-installation-wordpress-langue.png)
![Confirmation d'installation réussie de WordPress](screenshots/11-wordpress-installation-reussie.png)

Création et publication d'un article témoin (*« Test persistance Docker »*) :

![Rédaction de l'article dans l'éditeur WordPress](screenshots/12-wordpress-creation-article-editeur.png)
![Article publié sur la page d'accueil](screenshots/13-wordpress-article-publie.png)

### 6. Preuve de persistance des volumes

Arrêt et suppression des deux conteneurs, puis vérification que les volumes `dbdata` et `wpdata` sont toujours présents :

```bash
docker stop web db
docker rm web db
docker ps -a
docker volume ls
```

![Arrêt et suppression de web et db](screenshots/14-arret-suppression-web-db.png)
![Vérification docker ps -a et docker volume ls](screenshots/15-verif-ps-a-et-volumes.png)

Le site devient immédiatement inaccessible :

![Site inaccessible après suppression des conteneurs](screenshots/16-test-site-inaccessible-apres-suppression.png)

Recréation des conteneurs `db` et `web` branchés sur les **mêmes volumes** :

![Recréation des conteneurs db et web](screenshots/17-recreation-conteneurs-db-web.png)
![Nouveaux conteneurs actifs dans docker ps](screenshots/18-verif-nouveaux-conteneurs-docker-ps.png)

En rafraîchissant `http://localhost:3000/?p=5`, l'article est toujours bien présent malgré le changement de `CONTAINER ID` :

![Preuve de persistance : article retrouvé](screenshots/19-preuve-persistance-article-retrouve.png)

---

## 🔵 Niveau 2 (Engineer) — Dockerfile, Sécurité & Ressources

Objectif : versionner le projet sur GitHub, externaliser les variables sensibles dans `.env` (ignoré par Git), créer une image WordPress personnalisée avec un `HEALTHCHECK`, appliquer une politique de redémarrage (`unless-stopped`), limiter la RAM à `512 Mo` et inspecter le réseau virtuel.

### 1. Clonage du dépôt GitHub et organisation

```bash
mkdir -p ~/projets && cd ~/projets
git clone https://github.com/elsiou800/tp-docker-wordpress.git
cd tp-docker-wordpress
mkdir screenshots
ls -la
```

![Clonage du dépôt GitHub](screenshots/20-git-clone-depot.png)
![Création du dossier screenshots](screenshots/21-creation-dossier-screenshots.png)

### 2. Création du `.env` et du `.gitignore`

```bash
cat << 'EOF' > .env
MYSQL_ROOT_PASSWORD=root123
MYSQL_DATABASE=wordpress
MYSQL_USER=wp
MYSQL_PASSWORD=pass123
WORDPRESS_DB_HOST=db:3306
WORDPRESS_DB_USER=wp
WORDPRESS_DB_PASSWORD=pass123
WORDPRESS_DB_NAME=wordpress
EOF

echo ".env" >> .gitignore
```

![Création du fichier .env](screenshots/22-creation-fichier-env.png)
![Création du fichier .gitignore](screenshots/23-creation-gitignore.png)

### 3. Création du `Dockerfile` avec `HEALTHCHECK` et build

```dockerfile
FROM wordpress:6-apache

HEALTHCHECK --interval=30s --timeout=5s --start-period=15s --retries=3 \
  CMD curl -f http://localhost/ || exit 1
```

```bash
docker build -t mon-wordpress:1.0 .
```

![Création du Dockerfile avec HEALTHCHECK](screenshots/24-creation-dockerfile-healthcheck.png)
![Construction de l'image mon-wordpress:1.0](screenshots/25-build-image-mon-wordpress.png)

### 4. Relance des conteneurs avec `.env`, `restart policy` et limite mémoire

Suppression des conteneurs du Niveau 1 :

```bash
docker stop web db && docker rm web db
```

![Suppression des conteneurs du Niveau 1](screenshots/26-suppression-conteneurs-niveau1.png)

Lancement de `db` puis `web` :

```bash
docker run -d \
  --name db \
  --network wp-network \
  --env-file .env \
  --restart unless-stopped \
  -v dbdata:/var/lib/mysql \
  mysql:8.4

docker run -d \
  --name web \
  --network wp-network \
  --env-file .env \
  --restart unless-stopped \
  --memory="512m" \
  -v wpdata:/var/www/html \
  -p 3000:80 \
  mon-wordpress:1.0
```

![Lancement de MySQL avec .env et restart policy](screenshots/27-lancement-mysql-env-restart.png)
![Lancement de web, correction réseau et statut healthy](screenshots/28-lancement-web-err-reseau-et-healthy.png)

### 5. Vérification de la limite mémoire et inspection du réseau

```bash
docker stats --no-stream
docker network inspect wp-network
```

* `web` est bien plafonné à **`512MiB`**.
* `wp-network` utilise le sous-réseau `172.18.0.0/16` (passerelle `172.18.0.1`), avec `db` en `172.18.0.2/16` et `web` en `172.18.0.3/16`.

![Vérification de la limite mémoire avec docker stats](screenshots/29-verif-limite-memoire-docker-stats.png)
![Inspection du réseau wp-network](screenshots/30-inspect-reseau-wp-network.png)

### 6. Sauvegarde sur GitHub

```bash
git status
git commit -m "Niveau 2 : Dockerfile avec healthcheck et .gitignore"
git push
```

![git status confirmant que .env est ignoré](screenshots/31-git-status-env-ignore.png)
![Commit du Niveau 2](screenshots/33-git-commit-niveau2.png)
![Push réussi vers GitHub](screenshots/34-git-push-niveau2.png)

---

## 🟣 Niveau 3 (Architect) — Docker Compose & phpMyAdmin

Objectif : migrer l'ensemble de l'infrastructure dans un fichier déclaratif `docker-compose.yml`, ajouter **phpMyAdmin** sur le port `8081` et garder **MySQL isolé** (non exposé sur la machine hôte).

### 1. Nettoyage des conteneurs manuels du Niveau 2

```bash
docker stop web db && docker rm web db
docker ps -a
```

![Suppression des conteneurs du Niveau 2](screenshots/35-suppression-conteneurs-niveau2-et-ps-a.png)

### 2. Création et validation du `docker-compose.yml`

```yaml
services:
  db:
    image: mysql:8.4
    restart: unless-stopped
    environment:
      MYSQL_ROOT_PASSWORD: ${MYSQL_ROOT_PASSWORD}
      MYSQL_DATABASE: ${MYSQL_DATABASE}
      MYSQL_USER: ${MYSQL_USER}
      MYSQL_PASSWORD: ${MYSQL_PASSWORD}
    volumes:
      - dbdata:/var/lib/mysql
    networks:
      - wp-network

  web:
    build: .
    image: mon-wordpress:1.0
    restart: unless-stopped
    mem_limit: 512m
    ports:
      - "3000:80"
    environment:
      WORDPRESS_DB_HOST: ${WORDPRESS_DB_HOST}
      WORDPRESS_DB_USER: ${WORDPRESS_DB_USER}
      WORDPRESS_DB_PASSWORD: ${WORDPRESS_DB_PASSWORD}
      WORDPRESS_DB_NAME: ${WORDPRESS_DB_NAME}
    volumes:
      - wpdata:/var/www/html
    depends_on:
      - db
    networks:
      - wp-network

  phpmyadmin:
    image: phpmyadmin:5
    restart: unless-stopped
    ports:
      - "8081:80"
    environment:
      PMA_HOST: db
      PMA_PORT: "3306"
    depends_on:
      - db
    networks:
      - wp-network

volumes:
  dbdata:
  wpdata:

networks:
  wp-network:
    driver: bridge
```

![Création du docker-compose.yml partie 1](screenshots/36-creation-docker-compose-partie1.png)
![Création du docker-compose.yml partie 2](screenshots/37-creation-docker-compose-partie2.png)

Validation de la syntaxe YAML sans exposer les secrets :

```bash
docker compose config --quiet && echo "Configuration valide !"
```

![Validation de la syntaxe Docker Compose](screenshots/38-validation-syntaxe-docker-compose.png)

### 3. Lancement de la stack et vérifications

```bash
docker compose up -d --build
docker compose ps
```

![Lancement de la stack avec docker compose up -d --build](screenshots/39-docker-compose-up-build.png)
![État des 3 services avec docker compose ps](screenshots/40-docker-compose-ps-healthy.png)

Preuve que le port **MySQL 3306** n'est pas exposé sur l'hôte :

```bash
timeout 2 bash -c '</dev/tcp/localhost/3306' 2>&1 || echo "Port 3306 inaccessible depuis l'hôte"
```

![Test d'isolation du port 3306](screenshots/41-test-port-mysql-3306-inaccessible.png)

### 4. Accès à WordPress (`:3000`) et phpMyAdmin (`:8081`)

* **WordPress :** `http://localhost:3000`
* **phpMyAdmin :** `http://localhost:8081` (utilisateur `wp`, serveur interne `db:3306`)

![Installation WordPress sous Docker Compose](screenshots/42-compose-wordpress-installation.png)
![Accueil phpMyAdmin connecté à la base wordpress](screenshots/43-phpmyadmin-accueil-bdd-wordpress.png)
![Tables WordPress visibles dans phpMyAdmin](screenshots/44-phpmyadmin-tables-wordpress.png)

### 5. Arrêt propre et sauvegarde GitHub finale

```bash
docker compose down
docker compose ps -a
docker volume ls
```

`docker compose down` supprime les conteneurs et le réseau du projet, mais conserve les volumes (`tp-docker-wordpress_dbdata` et `tp-docker-wordpress_wpdata`).

![docker compose down et conservation des volumes](screenshots/45-docker-compose-down-et-volumes.png)

Commit et push du Niveau 3 sur GitHub :

```bash
git status
git add docker-compose.yml
git commit -m "Niveau 3 : Stack Docker Compose (WordPress, MySQL, phpMyAdmin)"
git push
```

![Commit et push du Niveau 3](screenshots/46-git-commit-push-niveau3.png)
![Dépôt GitHub final en public](screenshots/47-github-depot-final-public.png)

---

## ⚠️ Erreurs rencontrées et solutions

### 1. `docker: invalid reference format` (Niveau 1)
* **Cause :** Lors du lancement du conteneur MySQL, le nom de l'image `mysql:8.4` a été omis la première fois, puis un antislash `\` parasite est resté juste avant `mysql:8.4` sur une commande passée en une seule ligne.
* **Solution :** Retirer l'antislash et placer `mysql:8.4` en dernier argument de la commande `docker run`.

![Erreur docker invalid reference format](screenshots/err-01-mysql-invalid-reference-format.png)

### 2. `network wp-netork not found` & conflit de nom `/web` (Niveau 2)
* **Cause :** Faute de frappe dans le nom du réseau (`wp-netork` au lieu de `wp-network`). Docker avait déjà créé le conteneur `web` avant d'échouer au raccordement réseau, ce qui provoquait ensuite une erreur de conflit de nom.
* **Solution :** Supprimer le conteneur bloqué avec `docker rm web`, puis relancer la commande avec l'orthographe exacte `wp-network`.

*(Voir la capture `screenshots/28-lancement-web-err-reseau-et-healthy.png` ci-dessus.)*

### 3. `Author identity unknown` lors de `git commit`
* **Cause :** Git n'avait pas encore de nom ni d'adresse e-mail configurés dans cet environnement Ubuntu/WSL neuf.
* **Solution :** Configurer son identité une fois pour toutes :
  ```bash
  git config --global user.name "Votre Nom"
  git config --global user.email "votre-email@exemple.com"
  ```

![Erreur Git Author identity unknown](screenshots/err-02-git-author-identity-unknown.png)

### 4. Authentification `git push` refusée en HTTPS
* **Cause :** GitHub n'accepte plus le mot de passe classique du compte pour les opérations Git en HTTPS ; un premier collage contenait aussi un retour à la ligne Windows (`\r`).
* **Solution :** Générer un **Personal Access Token (classic)** avec le scope `repo`, activer `git config --global credential.helper store`, nettoyer `~/.git-credentials` et coller le token proprement avec l'icône de copie GitHub.

### 5. Autres blocages d'environnement (prérequis WSL & Docker)
* **`VirtualMachinePlatform` / redémarrage :** Activation nécessaire sous Windows avant de pouvoir installer la distribution Ubuntu.
* **`wsl: command not found` :** Commande Windows exécutée par erreur dans le terminal Ubuntu au lieu de PowerShell.
* **`Package 'docker-ce' has no installation candidate` :** Résolu en installant Docker Engine via le script officiel `https://get.docker.com`.

---

## 🔄 Commandes utiles au quotidien

```bash
# Démarrer la stack en arrière-plan
docker compose up -d

# Voir l'état des conteneurs et leur santé
docker compose ps

# Consulter les logs en temps réel
docker compose logs -f

# Arrêter et supprimer les conteneurs (en gardant les données)
docker compose down
```
