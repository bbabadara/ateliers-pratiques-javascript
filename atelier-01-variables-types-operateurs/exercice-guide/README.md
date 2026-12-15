# Exercice guidé — Variables, types et opérateurs

## Énoncé

Écrivez un programme JavaScript qui calcule le prix TTC d'un produit et affiche diverses informations.

## Ce que vous devez faire

1. Déclarez une constante `prixHT` avec une valeur numérique (par exemple `100`).
2. Déclarez une constante `tauxTVA` avec la valeur `0.20`.
3. Calculez le montant de la TVA et le prix TTC.
4. Affichez les résultats dans la console avec des template literals.
5. Déclarez une variable `estDisponible` (booléen) et affichez son type.
6. Testez une comparaison entre le prix TTC et une valeur donnée avec `===`.
7. Utilisez un opérateur logique pour vérifier si le prix est supérieur à 50 ET inférieur à 200.

## Squelette à compléter

```javascript
// TODO 1 : Déclarer la constante prixHT avec une valeur (ex: 100)

// TODO 2 : Déclarer la constante tauxTVA avec la valeur 0.20

// TODO 3 : Calculer le montant de la TVA et le prix TTC

// TODO 4 : Afficher les résultats avec des template literals
// Exemple : console.log(`Prix HT : ${prixHT} €`)

// TODO 5 : Déclarer une variable estDisponible (booléen) et afficher son type avec typeof

// TODO 6 : Tester si prixTTC est strictement égal à une valeur (ex: 120)

// TODO 7 : Utiliser un opérateur logique (&& ou ||) pour vérifier une condition composée
```

## Résultat attendu dans la console

```
Prix HT : 100 €
TVA (20%) : 20 €
Prix TTC : 120 €
Type de estDisponible : boolean
Le prix TTC est strictement égal à 120 : true
Le prix est compris entre 50 et 200 : true
```

## Vérification

Ouvrez le fichier JavaScript dans votre navigateur (ou exécutez avec `node`) et ouvrez la console pour voir les résultats.

---
