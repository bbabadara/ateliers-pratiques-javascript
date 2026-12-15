# Exercice guidé — Tests unitaires avec Jest

## Énoncé

Écrivez des tests unitaires pour une bibliothèque de fonctions utilitaires.

## Ce que vous devez faire

1. Initialisez un projet Node.js avec `npm init -y`.
2. Installez Jest : `npm install --save-dev jest`.
3. Créez un fichier `fonctions.js` avec les fonctions suivantes :
   - `additionner(a, b)` : Retourne la somme de deux nombres.
   - `soustraire(a, b)` : Retourne la différence de deux nombres.
   - `multiplier(a, b)` : Retourne le produit de deux nombres.
   - `diviser(a, b)` : Retourne le quotient de deux nombres (lance une erreur si b === 0).
   - `estPair(nombre)` : Retourne true si le nombre est pair.
4. Créez un fichier `fonctions.test.js` avec des tests pour chaque fonction.
5. Lancez les tests avec `npm test`.

## Squelette à compléter

```javascript
// fonctions.js
function additionner(a, b) {
    // TODO 1 : Retourner a + b
}

function soustraire(a, b) {
    // TODO 2 : Retourner a - b
}

function multiplier(a, b) {
    // TODO 3 : Retourner a * b
}

function diviser(a, b) {
    // TODO 4 : Retourner a / b (lancer une erreur si b === 0)
}

function estPair(nombre) {
    // TODO 5 : Retourner true si le nombre est pair
}

module.exports = { additionner, soustraire, multiplier, diviser, estPair };
```

```javascript
// fonctions.test.js
const { additionner, soustraire, multiplier, diviser, estPair } = require('./fonctions');

// TODO 6 : Tester additionner
test('additionner additionne deux nombres', () => {
    // TODO : expect(additionner(2, 3)).toBe(5);
});

// TODO 7 : Tester soustraire
test('soustraire soustrait deux nombres', () => {
    // TODO : expect(soustraire(10, 4)).toBe(6);
});

// TODO 8 : Tester multiplier
test('multiplier multiplie deux nombres', () => {
    // TODO : expect(multiplier(3, 7)).toBe(21);
});

// TODO 9 : Tester diviser
test('diviser divise deux nombres', () => {
    // TODO : expect(diviser(10, 2)).toBe(5);
});

// TODO 10 : Tester diviser par zéro
test('diviser lance une erreur si diviseur est zéro', () => {
    // TODO : expect(() => diviser(10, 0)).toThrow();
});

// TODO 11 : Tester estPair
test('estPair retourne true pour un nombre pair', () => {
    // TODO : expect(estPair(4)).toBe(true);
});
```

## Résultat attendu

```
PASS fonctions.test.js
✓ additionner additionne deux nombres
✓ soustraire soustrait deux nombres
✓ multiplier multiplie deux nombres
✓ diviser divise deux nombres
✓ diviser lance une erreur si diviseur est zéro
✓ estPair retourne true pour un nombre pair

Test Suites: 1 passed, 1 total
Tests:       6 passed, 6 total
Snapshots:   0 total
Time:        0.123 s
```

## Vérification

Lancez les tests avec `npm test` et vérifiez que tous les tests passent.

---
