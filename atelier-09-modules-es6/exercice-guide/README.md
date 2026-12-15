# Exercice guidé — Calculatrice modulaire

## Énoncé

Créez une petite application de calculatrice avec des modules ES6+.

## Ce que vous devez faire

1. Créez un fichier `operations.js` qui exporte :
   - Une fonction `additionner(a, b)` qui retourne la somme
   - Une fonction `soustraire(a, b)` qui retourne la différence
   - Une fonction `multiplier(a, b)` qui retourne le produit
   - Une fonction `diviser(a, b)` qui retourne le quotient

2. Créez un fichier `main.js` qui :
   - Importe les fonctions depuis `operations.js`
   - Appelle chaque fonction avec des valeurs de test
   - Affiche les résultats dans la console

## Squelette à compléter

```javascript
// utils/operations.js
// TODO 1 : Exporter une fonction additionner(a, b)
// TODO 2 : Exporter une fonction soustraire(a, b)
// TODO 3 : Exporter une fonction multiplier(a, b)
// TODO 4 : Exporter une fonction diviser(a, b)
```

```javascript
// main.js
// TODO 1 : Importer les fonctions depuis './operations.js'
// TODO 2 : Appeler chaque fonction avec des valeurs de test
// TODO 3 : Afficher les résultats dans la console
```

## Résultat attendu

```
5 + 3 = 8
10 - 4 = 6
6 * 7 = 42
10 / 2 = 5
```

## Vérification

Ouvrez le fichier `index.html` (avec `<script type="module" src="main.js"></script>`) dans votre navigateur et ouvrez la console pour voir les résultats.

---
