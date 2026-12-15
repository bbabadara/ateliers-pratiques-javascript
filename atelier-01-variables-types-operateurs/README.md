# Atelier 01 — Variables, types et opérateurs

## Objectifs

À la fin de cet atelier, vous serez capable de :

1. Déclarer des variables avec `let`, `const` et `var` ;
2. Comprendre les types de données en JavaScript (`string`, `number`, `boolean`, `null`, `undefined`, `object`) ;
3. Utiliser l'opérateur `typeof` pour vérifier le type d'une variable ;
4. Manipuler les opérateurs arithmétiques, de comparaison et logiques ;
5. Comprendre la différence entre `==` et `===` ;
6. Utiliser les template literals (f-strings JavaScript).

---

## 1. Les variables en JavaScript

JavaScript possède trois façons de déclarer des variables :

| Mot-clé | Modifiable | Redéclarable | Portée | Recommandation |
|---------|------------|--------------|--------|----------------|
| `let` | Oui | Non | Bloc | À utiliser par défaut |
| `const` | Non | Non | Bloc | À utiliser si la valeur ne change pas |
| `var` | Oui | Oui | Fonction | À éviter (ancienne syntaxe) |

```javascript
let age = 25;           // Peut être modifié plus tard
const nom = "Dupont";   // Ne peut pas être modifié
var ville = "Lyon";     // Ancienne syntaxe (éviter)
```

---

## 2. Les types de données

JavaScript est **dynamiquement typé** : le type d'une variable est déterminé à l'exécution.

| Type | Exemple | Opérateur `typeof` |
|------|---------|-------------------|
| `String` | `"Bonjour"`, `'Monde'` | `"string"` |
| `Number` | `42`, `3.14`, `-7` | `"number"` |
| `Boolean` | `true`, `false` | `"boolean"` |
| `null` | `null` | `"object"` (bug historique de JS) |
| `undefined` | `undefined` | `"undefined"` |
| `Object` | `{ nom: "Alice" }`, `[1, 2, 3]` | `"object"` |
| `Symbol` | `Symbol("id")` | `"symbol"` |
| `Function` | `function() {}` | `"function"` |

### Vérifier le type d'une variable

```javascript
let x = 42;
console.log(typeof x);  // "number"

let nom = "Alice";
console.log(typeof nom);  // "string"

let estConnecte = true;
console.log(typeof estConnecte);  // "boolean"
```

---

## 3. Les opérateurs

### Opérateurs arithmétiques

| Opérateur | Nom | Exemple | Résultat |
|-----------|-----|---------|----------|
| `+` | Addition | `5 + 3` | `8` |
| `-` | Soustraction | `10 - 4` | `6` |
| `*` | Multiplication | `6 * 7` | `42` |
| `/` | Division | `10 / 3` | `3.3333333333333335` |
| `%` | Modulo (reste) | `10 % 3` | `1` |
| `**` | Puissance | `2 ** 3` | `8` |
| `++` | Incrémentation | `x++` | `x + 1` |
| `--` | Décrémentation | `x--` | `x - 1` |

### Opérateurs de comparaison

| Opérateur | Nom | Exemple | Résultat |
|-----------|-----|---------|----------|
| `==` | Égalité (avec conversion de type) | `5 == "5"` | `true` |
| `===` | Égalité stricte (sans conversion) | `5 === "5"` | `false` |
| `!=` | Inégalité (avec conversion) | `5 != 3` | `true` |
| `!==` | Inégalité stricte (sans conversion) | `5 !== "5"` | `true` |
| `>` | Strictement supérieur | `5 > 3` | `true` |
| `<` | Strictement inférieur | `5 < 3` | `false` |
| `>=` | Supérieur ou égal | `5 >= 5` | `true` |
| `<=` | Inférieur ou égal | `5 <= 5` | `true` |

> **Règle d'or :** Utilisez toujours `===` et `!==` plutôt que `==` et `!=` pour éviter les conversions de type inattendues.

### Opérateurs logiques

| Opérateur | Nom | Exemple | Résultat |
|-----------|-----|---------|----------|
| `&&` | ET logique | `true && false` | `false` |
| `\|\|` | OU logique | `true \|\| false` | `true` |
| `!` | NON logique | `!true` | `false` |

---

## 7. Les template literals (f-strings JavaScript)

Les template literals permettent d'insérer des variables dans une chaîne de caractères avec la syntaxe `${variable}` :

```javascript
let nom = "Alice";
let age = 25;
console.log(`Bonjour ${nom}, vous avez ${age} ans.`);
// Affiche : Bonjour Alice, vous avez 25 ans.
```

Vous pouvez aussi faire des calculs directement dans les template literals :

```javascript
let prix = 100;
let tva = 0.20;
console.log(`Prix TTC : ${prix * (1 + tva)} €`);
```

---

## 7. Exercices

### Exercice guidé

Voir le dossier `exercice-guide/`. Vous y trouverez un énoncé pas à pas pour manipuler les variables, types et opérateurs en JavaScript.

### Exercice libre

Voir le dossier `exercice-libre/`. Énoncé autonome pour pratiquer les variables, types et opérateurs.

---
