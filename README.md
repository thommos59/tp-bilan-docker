# TP Bilan Docker

Déploiement de WordPress et Zabbix avec Docker sur Debian 12.

## Installation
git clone https://github.com/thommos59/tp-bilan-docker.git
cd tp-bilan-docker
./install_docker.sh
docker compose up -d
docker compose ps

## Accès
- WordPress : http://IP:8080
- Zabbix : http://IP:8081 (Admin / zabbix)






# TP Bilan intermédiaire SISR – WordPress et Zabbix avec Docker

**Nom :** Moskalik Thomas

**Classe :** BTS SIO SISR B2

**Nom de la machine :** `Debian12-Docker`

## Introduction

L'objectif de ce TP est d'installer une VM Debian minimaliste sur Proxmox, d'écrire un script Bash qui installe Docker et Docker Compose, puis de déployer WordPress et Zabbix dans des conteneurs avec un mapping de ports. Le projet est ensuite poussé sur un repository GitHub public, qu'on peut récupérer avec `git clone`.

Mot de passe utilisé partout : `Sio%2026`.

## Étape 1 : Installation de la VM minimaliste sur Proxmox

On prend une VM Debian 12 sur Proxmox.

### 1.1 Vérification du réseau et installation de Git

On relève l'IP de la VM avec `ip a` : c'est elle qu'on utilise pour accéder à WordPress et Zabbix.

```bash
ip a
ping -c 4 deb.debian.org
apt update
apt install -y git
```

 résultat de `ip a` et du `ping`.

![image.png](images/image.png)

![image.png](images/image%201.png)

### Explication des commandes

- `ip a` : affiche les adresses IP de la VM.
- `ping -c 4` : envoie 4 paquets pour tester l'accès à Internet.
- `apt update` : met à jour la liste des paquets.
- `apt install -y git` : installe Git pour envoyer le projet sur GitHub.

## Étape 2 : Script install_[docker.sh](http://docker.sh)

### 2.1 Création du script

```bash
mkdir tp-bilan-docker
cd tp-bilan-docker
nano install_docker.sh
```

Contenu du script :

```bash
#!/bin/bash
# Installe Docker et Docker Compose (dernière version)
apt update
apt install -y curl
curl -fsSL https://get.docker.com | sh
docker --version
docker compose version
```

On utilise le script officiel de Docker (`get.docker.com`). Il installe toujours la dernière version de Docker avec Docker Compose.

### 2.2 Exécution du script

```bash
bash install_docker.sh
```

![image.png](images/image%202.png)

### Explication des commandes

- `#!/bin/bash` : indique que le script s'exécute avec Bash.
- `apt install -y curl` : installe curl pour télécharger le script Docker.
- `curl -fsSL https://get.docker.com | sh` : télécharge le script officiel Docker et l'exécute.
- `docker --version` / `docker compose version` : affichent les versions installées.
- `bash install_docker.sh` : lance le script.

## Étape 3 : Installation de WordPress et Zabbix avec Docker

### 3.1 Création du fichier docker-compose.yml

Un seul fichier décrit les 5 conteneurs : WordPress et sa base MariaDB, Zabbix server, l'interface web Zabbix et sa base PostgreSQL.

```bash
nano docker-compose.yml
```

```yaml
services:
  wordpress-db:
    image: mariadb
    environment:
      MARIADB_DATABASE: wordpress
      MARIADB_USER: wordpress
      MARIADB_PASSWORD: "Sio%2026"
      MARIADB_ROOT_PASSWORD: "Sio%2026"

  wordpress:
    image: wordpress
    ports:
      - "8080:80"
    environment:
      WORDPRESS_DB_HOST: wordpress-db
      WORDPRESS_DB_NAME: wordpress
      WORDPRESS_DB_USER: wordpress
      WORDPRESS_DB_PASSWORD: "Sio%2026"

  zabbix-db:
    image: postgres:16
    environment:
      POSTGRES_DB: zabbix
      POSTGRES_USER: zabbix
      POSTGRES_PASSWORD: "Sio%2026"

  zabbix-server:
    image: zabbix/zabbix-server-pgsql:alpine-7.0-latest
    environment:
      DB_SERVER_HOST: zabbix-db
      POSTGRES_DB: zabbix
      POSTGRES_USER: zabbix
      POSTGRES_PASSWORD: "Sio%2026"

  zabbix-web:
    image: zabbix/zabbix-web-nginx-pgsql:alpine-7.0-latest
    ports:
      - "8081:8080"
    environment:
      DB_SERVER_HOST: zabbix-db
      POSTGRES_DB: zabbix
      POSTGRES_USER: zabbix
      POSTGRES_PASSWORD: "Sio%2026"
      ZBX_SERVER_HOST: zabbix-server
```

![image.png](images/image%203.png)

Mapping de ports choisi :

| Service | Port VM | Port conteneur |
| --- | --- | --- |
| WordPress | 8080 | 80 |
| Zabbix web | 8081 | 8080 |

### 3.2 Lancement des conteneurs

```bash
docker compose up -d
docker compose ps
```

![image.png](images/image%204.png)

![image.png](images/image%205.png)

### 3.3 Test de WordPress

Dans le navigateur, on va sur `http://IP_VM:8080`. On choisit la langue, puis on remplit le titre du site, l'utilisateur admin et le mot de passe `Sio%2026`.

![image.png](images/image%206.png)

![image.png](images/image%207.png)

### 3.4 Test de Zabbix

On va sur `http://IP_VM:8081` et on se connecte avec le compte par défaut `Admin` / `zabbix`.

![image.png](images/image%208.png)

### Explication des commandes

- `image` : image Docker téléchargée depuis Docker Hub.
- `environment` : variables passées au conteneur (nom de la base, utilisateur, mot de passe).
- `ports: "8080:80"` : mapping de ports, le port 8080 de la VM renvoie vers le port 80 du conteneur.
- `docker compose up -d` : télécharge les images et lance les conteneurs en arrière-plan.
- `docker compose ps` : affiche l'état des conteneurs.

## Étape 4 : Création du repository GitHub

### 4.1 Création du repository

Sur GitHub, on clique sur « New repository ». On le nomme `tp-bilan-docker`, on le met en **Public** (pour que n'importe qui puisse faire un `git clone`), sans README. On clique sur « Create repository ».

![image.png](images/image%209.png)

### 4.2 Création d'un token

GitHub n'accepte plus le mot de passe pour `git push`. On crée un token : Settings > Developer settings > Personal access tokens > Tokens (classic) > Generate new token, on coche `repo` et on copie le token.

### 4.3 Envoi du projet

```bash
git config --global user.name "thommos59"
git config --global user.email "thommos59@gmail.com"
git init
git add .
git commit -m "TP bilan"
git remote add origin https://github.com/thommos59/tp-bilan-docker.git
git push -u origin master
```

Au `push`, on entre le pseudo GitHub puis le token à la place du mot de passe.

![image.png](images/image%2010.png)

### Explication des commandes

- `git config --global` : définit le nom et le mail des commits (obligatoire pour faire un commit).
- `git init` : transforme le dossier en dépôt Git.
- `git add .` : ajoute tous les fichiers au prochain commit.
- `git commit -m` : enregistre une version des fichiers avec un message.
- `git remote add origin` : lie le dépôt local au repository GitHub.
- `git push -u origin master` : envoie les fichiers sur GitHub.

## Étape 5 : Rédaction du README

### 5.1 Création du README

```bash
nano README.md
```

Le README explique comment récupérer le projet, installer Docker, lancer les conteneurs et accéder à WordPress et Zabbix.

Contenu :

```markdown
# TP Bilan Docker

Déploiement de WordPress et Zabbix avec Docker sur Debian 12.

## Installation

git clone https://github.com/thommos59/tp-bilan-docker.git
cd tp-bilan-docker
bash install_docker.sh
docker compose up -d
docker compose ps

## Accès

- WordPress : http://IP:8080
- Zabbix : http://IP:8081 (Admin / zabbix)
```

### 5.2 Envoi du README

```bash
git add README.md
git commit -m "Ajout du README"
git push
```

![image.png](images/image%2011.png)

## Conclusion

La VM Debian 12 minimaliste tourne sur Proxmox. Le script `install_docker.sh` installe la dernière version de Docker et Docker Compose. WordPress (port 8080) et Zabbix (port 8081) fonctionnent dans des conteneurs. Le projet est sur un repository GitHub public et peut être récupéré avec `git clone`.
