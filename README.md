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
