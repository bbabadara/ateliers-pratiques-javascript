# Atelier 00 — Premier programme en JavaScript

## Objectifs

À la fin de cet atelier, vous serez capable de :

1. Comprendre ce qu'est JavaScript et où il s'exécute (navigateur et Node.js) ;
2. Écrire un premier script JavaScript avec `console.log` et `alert` ;
3. Exécuter un programme JavaScript dans le navigateur et avec Node.js ;
4. Déclarer et utiliser des variables avec `let`, `const` et `var` ;
5. Afficher des valeurs dans la console du navigateur ou du terminal.

---

## 1. Qu'est-ce que JavaScript ?

JavaScript est un langage de programmation interprété qui s'exécute principalement dans le navigateur web. Depuis l'arrivée de Node.js, JavaScript peut également s'exécuter côté serveur.

**Où exécuter du JavaScript ?**

| Environnement | Utilisation | Exécution |
|--------------|-------------|-----------|
| Navigateur web | Pages web interactives, SPA, manipulation du DOM | Directement dans le navigateur |
| Node.js | Serveur, scripts CLI, outils de build | `node script.js` |

---

## 2. Votre premier programme JavaScript

### Dans le navigateur

Créez un fichier `index.html` :

```html
<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <title>Mon premier script JavaScript</title>
</head>
<body>
    <h1>Bonjour le monde</h1>
    <script>
        console.log("Bonjour le monde depuis JavaScript !");
        alert("Hello !");
    </script>
</body>
</html>
```

Ouvrez ce fichier dans votre navigateur et ouvrez la console des développeurs (F12 → onglet Console) pour voir le résultat.

### Avec Node.js

Créez un fichier `bonjour.js` :

```javascript
console.log("Bonjour le monde depuis Node.js !");
```

Exécutez-le dans un terminal :

```bash
node bonjour.js
```

---

## 3. Les variables en JavaScript

JavaScript possède trois mots-clés pour déclarer des variables :

| Mot-clé | Modifiable | Redéclarable | Portée |
|---------|------------|--------------|--------|
| `var` | Oui | Oui | Fonction |
| `let` | Oui | Non | Bloc |
| `const` | Non | Non | Bloc |

```javascript
let age = 25;           // Peut être modifié
const nom = "Dupont";   // Ne peut pas être modifié
var ville = "Lyon";     // Ancienne syntaxe (à éviter aujourd'hui)
```

**Règle d'or :** Utilisez `const` par défaut, et `let` uniquement si vous devez modifier la valeur plus tard. Évitez `var`.

---

## 4. Les types de données

JavaScript est dynamiquement typé :

| Type | Exemple | Description |
|------|---------|-------------|
| `String` | `"Bonjour"` | Texte |
| `Number` | `42`, `3.14` | Nombre entier ou décimal |
| `Boolean` | `true`, `false` | Vrai ou faux |
| `null` | `null` | Absence de valeur intentionnelle |
| `undefined` | `undefined` | Variable déclarée mais non initialisée |
| `Object` | `{ nom: "Alice" }` | Objet |
| `Symbol` | `Symbol("id")` | Identifiant unique |

Pour connaître le type d'une variable, utilisez `typeof` :

```javascript
console.log(typeof "Bonjour");  // "string"
console.log(typeof 42);         // "number"
console.log(typeof true);       // "boolean"
```

---

## 5. Les opérateurs

| Opérateur | Nom | Exemple |
|-----------|-----|---------|
| `+` | Addition | `5 + 3` → `8` |
| `-` | Soustraction | `10 - 4` → `6` |
| `*` | Multiplication | `6 * 7` → `42` |
| `/` | Division | `10 / 3` → `3.333...` |
| `%` | Modulo (reste) | `10 % 3` → `1` |
| `**` | Puissance | `2 ** 3` → `8` |
| `==` | Égalité (avec conversion) | `5 == "5"` → `true` |
| `===` | Égalité stricte (sans conversion) | `5 === "5"` → `false` |
| `!=` | Inégalité | `5 != 3` → `true` |
| `!==` | Inégalité stricte | `5 !== "5"` → `true` |
| `&&` | ET logique | `true && false` → `false` |
| `\|\|` | OU logique | `true \|\| false` → `true` |
| `!` | NON logique | `!true` → `false` |

---

## 6. Exemple complet : calculatrice simple

```javascript
let prixHT = 100;
let tva = 0.20;
let montantTva = prixHT * tva;
let prixTTC = prixHT + montantTva;

console.log("Prix HT : " + prixHT + " €");
console.log("TVA (20%) : " + montantTva + " €");
console.log("Prix TTC : " + prixTTC + " €");

// Utilisation de template literals (template literals)
console.log(`Prix final : ${prixTTC} €`);
```

---

## 7. Exercices

### Exercice guidé

Voir le dossier `exercice-guide/`. Vous y trouverez un énoncé pas à pas pour créer votre premier programme JavaScript.

### Exercice libre

Voir le dossier `exercice-libre/`. Énoncé autonome pour pratiquer les variables, types et opérateurs.

---
