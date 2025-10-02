# Guide complet d'installation

Ce guide explique comment cloner, installer et lancer ce projet sur votre machine locale.

## Prérequis

Assurez-vous d'avoir les outils suivants installés sur votre machine :
- [Git](https://git-scm.com/downloads)
- [Python 3.10](https://www.python.org/downloads/)
- [Docker et docker compose](https://www.docker.com/)

## Cloner le dépôt

```bash
git clone https://github.com/remiv1/Intranet.git
cd Intranet
```

## Créer les secrets et environnements

> Créer le fichier .env

```bash
cp .env.example .env
sudo nano .env
```

> Personnaliser les mots de passe et éventuels identifiants

```bash
sudo chmod 600 .env
```

> Lancer le projet

```bash
docker compose --build -d
```

> En cas de soucis, reportez-vous à la section 🐛 Résolution de Problèmes Courants dans le [readme](https://github.com/remiv1/Intranet###🐛%20Résolution%20de%20Problèmes%20Courants)