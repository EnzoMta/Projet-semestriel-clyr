# Clyr

Plateforme de paiement en ligne, sur le modèle d'une marketplace

## Présentation

Clyr permet à des marchands d'encaisser des paiements, de répartir les montants entre plusieurs vendeurs et de prélever une commission. La détection de fraude est développée par l'équipe Data

## Fonctionnalités prévues

- Création et gestion des paiements
- Répartition des montants entre vendeurs
- Commissions
- Remboursements partiels et complets
- Échange avec le moteur de fraude
- Simulation d'un prestataire de paiement (PSP)
- Webhooks marchands
- Interfaces marchand et administrateur

## Stack envisagée

Ces choix restent à confirmer au jalon J3

- Node.js et TypeScript
- Fastify
- PostgreSQL
- MongoDB
- RabbitMQ
- Docker

Le prototype actuel utilise Express, Nodemon et PostgreSQL 17, via Docker Compose

## Organisation cible

- `services/` : API, workers et services de paiement
- `apps/` : interfaces
- `packages/` : code partagé
- `docs/` : documentation

Cette arborescence n'est pas encore en place

## Lancer le prototype

Prérequis : [Docker Desktop](https://www.docker.com/products/docker-desktop/) et Git. Node.js n'est pas requis sur la machine : il tourne dans le conteneur.

```bash
git clone https://github.com/EnzoMta/Projet-semestriel-clyr.git
cd Projet-semestriel-clyr
cp .env.example .env
docker compose up --build
```

`.env.example` contient déjà les variables locales de Postgres (`DB_DATABASE`, `DB_USERNAME`, `DB_PASSWORD`). Le fichier `.env` n'est pas versionné.

L'API répond sur http://localhost:3000 :

```json
{"message":"Clyr API OK"}
```

Postgres est exposé sur le port 5432. Le prototype démarre la base et attend qu'elle soit prête. La route actuelle ne lit pas encore la base
