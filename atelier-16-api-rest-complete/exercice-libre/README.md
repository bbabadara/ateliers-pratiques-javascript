# Exercice libre — API REST complète : Gestion de commandes

## Énoncé

Concevez, sans squelette fourni, une API REST complète pour gérer des commandes avec Express et SQLite.

## Fonctionnalités attendues

| Méthode | URL | Rôle |
|---------|-----|------|
| GET | `/api/commandes` | Liste toutes les commandes |
| GET | `/api/commandes/:id` | Récupère une commande par ID |
| POST | `/api/commandes` | Crée une commande |
| PUT | `/api/commandes/:id` | Met à jour une commande |
| DELETE | `/api/commandes/:id` | Supprime une commande |

## Contraintes

- Aucun squelette n'est fourni.
- Utilisez Express et better-sqlite3.
- Une commande a : id, client, date, statut, total.
- Retournez des codes HTTP appropriés (200, 201, 204, 400, 404).
- Validez les données d'entrée.

## Livrable attendu

Un fichier `serveur.js` qui implémente une API REST complète pour gérer des commandes.

Bonne chance !
