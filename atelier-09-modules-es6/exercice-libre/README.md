# Exercice libre — Système de gestion de stock modulaire

## Énoncé

Concevez, sans squelette fourni, un petit système de gestion de stock avec des modules ES6+.

## Fonctionnalités attendues

1. Créez un module `produits.js` qui exporte :
   - Un tableau de produits (chaque produit a : `id`, `nom`, `prix`, `quantite`)
   - Une fonction `ajouterProduit(produit)` qui ajoute un produit au tableau
   - Une fonction `calculerValeurTotale()` qui retourne la valeur totale du stock

2. Créez un fichier `main.js` qui :
   - Importe les fonctions depuis `produits.js`
   - Ajoute quelques produits
   - Affiche la valeur totale du stock

## Contraintes

- Aucun squelette n'est fourni.
- Utilisez `export` et `import` (ES6 modules).
- Utilisez `<script type="module">` dans le fichier HTML.

## Exemple de sortie attendue

```
Produit : Stylo - 1.50 € (x 10)
Produit : Cahier - 3.20 € (x 5)
Produit : Ordinateur - 999.99 € (x 2)
Valeur totale du stock : 2044.48 €
```

## Livrable attendu

Un fichier HTML avec des modules JavaScript séparés qui gèrent un stock de produits.

Bonne chance !
