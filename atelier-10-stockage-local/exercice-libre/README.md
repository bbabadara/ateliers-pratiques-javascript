# Exercice libre — Panier d'achat persistant

## Énoncé

Concevez, sans squelette fourni, un panier d'achat qui persiste dans le `localStorage`.

## Fonctionnalités attendues

1. Une liste de produits avec nom et prix.
2. Un bouton "Ajouter au panier" pour chaque produit.
3. Une affichage du panier avec les articles ajoutés et le total.
4. Le panier doit être sauvegardé dans le `localStorage` pour persister entre les rechargements de page.
5. Possibilité de vider le panier.

## Contraintes

- Aucun squelette n'est fourni.
- Utilisez `localStorage` pour stocker le panier.
- Utilisez `JSON.stringify()` et `JSON.parse()` pour sérialiser/désérialiser le panier.
- Affichez le total du panier.

## Exemple de sortie attendue

```
=== PANIER ===
Stylo - 1.50 € x 2 = 3.00 €
Cahier - 3.20 € x 1 = 3.20 €
Total : 6.20 €

[Bouton Vider le panier]
```

## Livrable attendu

Un fichier HTML avec du JavaScript qui gère un panier d'achat persistant dans le `localStorage`.

Bonne chance !
