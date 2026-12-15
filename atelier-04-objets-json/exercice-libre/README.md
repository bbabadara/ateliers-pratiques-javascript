# Exercice libre — Catalogue de produits en JSON

## Énoncé

Concevez, sans squelette fourni, un petit gestionnaire de catalogue de produits en JavaScript.

## Contraintes

- Aucun squelette n'est fourni : créez le fichier JavaScript vous-même.
- Créez un tableau de produits. Chaque produit est un objet avec : `id`, `nom`, `prix`, `quantite`, `categorie`.
- Écrivez une fonction `ajouterProduit(produits, produit)` qui ajoute un produit au tableau.
- Écrivez une fonction `calculerValeurTotale(produits)` qui retourne la somme de `prix * quantite` pour tous les produits.
- Écrivez une fonction `rechercherParCategorie(produits, categorie)` qui retourne les produits d'une catégorie donnée.
- Convertissez le tableau en JSON avec `JSON.stringify()` et affichez-le.
- Reconstituez le tableau à partir du JSON avec `JSON.parse()`.

## Exemple de sortie attendue

```
Produit : Stylo - 1.50 € (x 10) - Papeterie
Produit : Cahier - 3.20 € (x 5) - Papeterie
Produit : Ordinateur - 999.99 € (x 2) - Informatique
Valeur totale : 2044.48 €
Produits de papeterie : Stylo, Cahier
JSON : [{"id":1,"nom":"Stylo","prix":1.5,"quantite":10,"categorie":"Papeterie"},...]
```

## Livrable attendu

Un fichier JavaScript qui affiche les résultats dans la console.

Bonne chance !
