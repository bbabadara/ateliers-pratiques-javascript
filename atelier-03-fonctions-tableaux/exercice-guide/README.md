# Exercice guidé — Gestion de produits avec fonctions et tableaux

## Énoncé

Écrivez un programme JavaScript qui gère une liste de produits avec des fonctions et des tableaux.

## Ce que vous devez faire

1. Déclarez un tableau `produits` contenant au moins 3 objets. Chaque produit est un objet avec : `nom`, `prix`, `quantite`.
2. Écrivez une fonction `afficherProduits(produits)` qui affiche tous les produits.
3. Écrivez une fonction `calculerValeurTotale(produits)` qui retourne la somme de `prix * quantite` pour tous les produits.
4. Écrivez une fonction `chercherProduit(produits, nom)` qui cherche un produit par nom et retourne son objet, ou `null` si non trouvé.
5. Testez les fonctions dans votre script.

## Squelette à compléter

```javascript
// TODO 1 : Déclarer le tableau produits avec 3 objets minimum
// Chaque produit : { nom: "...", prix: ..., quantite: ... }

// TODO 2 : Écrire la fonction afficherProduits(produits)
function afficherProduits(produits) {
    // ...
}

// TODO 3 : Écrire la fonction calculerValeurTotale(produits)
function calculerValeurTotale(produits) {
    // ...
    return total;
}

// TODO 4 : Écrire la fonction chercherProduit(produits, nom)
function chercherProduit(produits, nom) {
    // ...
    return null;
}

// TODO 5 : Tester les fonctions
afficherProduits(produits);
console.log("Valeur totale : " + calculerValeurTotale(produits) + " €");
let resultat = chercherProduit(produits, "Cahier");
if (resultat) {
    console.log("Trouvé : " + resultat.nom + " - " + resultat.prix + " €");
} else {
    console.log("Produit non trouvé");
}
```

## Résultat attendu

```
Stylo - 1.50 € (x 10)
Cahier - 3.20 € (x 5)
Ordinateur - 999.99 € (x 2)
Valeur totale : 2044.48 €
Trouvé : Cahier - 3.2 €
```

## Vérification

Ouvrez le fichier JavaScript dans votre navigateur (ou exécutez avec `node`) et ouvrez la console pour voir les résultats.

---
