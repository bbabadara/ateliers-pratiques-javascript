# Exercice libre — Système de gestion de stock

## Énoncé

Concevez, sans squelette fourni, un système de gestion de stock avec Node.js, Express et SQLite.

## Fonctionnalités attendues

1. Une table `produits` avec : id, nom, prix, quantite.
2. `GET /produits` : Liste tous les produits.
3. `POST /produits` : Ajoute un produit.
4. `PUT /produits/:id` : Met à jour la quantité d'un produit.
5. `DELETE /produits/:id` : Supprime un produit.

## Contraintes

- Aucun squelette n'est fourni.
- Utilisez Express et better-sqlite3.
- Retournez des codes HTTP appropriés (200, 201, 404).
- Validez que le produit existe avant de le mettre à jour ou supprimer.

## Livrable attendu

Un fichier `serveur.js` qui implémente une API REST complète pour la gestion de stock.

Bonne chance !
