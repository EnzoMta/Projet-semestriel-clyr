# Plateforme de paiement en ligne - Clyr

## Présentation

L'objectif est de développer une plateforme de paiement en ligne (exemple : Stripe) avec un fonctionnement de marketplace. Elle permettra aux marchands de gérer les paiements de leurs clients et de répartir les montants entre plusieurs vendeurs, tout en prenant une commission. Le projet prévoit un système de détection de fraude développé avec l'équipe Data

## Fonctionnalités prévues

- Création et gestion des paiements
- Répartition des paiements entre les vendeurs
- Gestion des commissions
- Remboursements partiels et complets
- Détection de fraude
- Simulation d'un prestataire de paiement (PSP)
- Envoi de notifications aux marchands via des webhooks
- Interfaces de gestion pour les marchands et les administrateurs

## Technologies utilisées (à revoir)

- Node.js
- TypeScript
- Fastify
- PostgreSQL
- MongoDB
- RabbitMQ
- Docker

## Organisation du projet

Le dépôt sera organisé de la manière suivante :

- `services/` : API, workers et services de paiement
- `apps/` : interfaces utilisateur
- `packages/` : outils et composants partagés
- `docs/` : documentation du projet


## État du projet

Le projet est actuellement en phase de conception et de mise en place de l'environnement technique.