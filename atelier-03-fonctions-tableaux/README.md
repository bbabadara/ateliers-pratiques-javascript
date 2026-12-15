# Atelier 03 — Fonctions et tableaux

## Objectifs

À la fin de cet atelier, vous serez capable de :

1. Déclarer et appeler des fonctions avec le mot-clé `function` ;
2. Utiliser des paramètres et des valeurs de retour (`return`) ;
3. Définir des paramètres par défaut ;
4. Utiliser les expressions fléchées (arrow functions) ;
5. Créer et manipuler des tableaux ;
6. Utiliser les méthodes `map()`, `filter()`, `filter()`, `reduce()`, `forEach()` ;
7. Comprendre la portée des variables (portée de bloc vs portée de fonction).

---

## 1. Les fonctions en JavaScript

### Déclaration de fonction

```javascript
function direBonjour(nom) {
    return "Bonjour " + nom + " !";
}

console.log(direBonjour("Alice"));  // Affiche : Bonjour Alice !
```

### Paramètres par défaut

```javascript
function saluer(nom, message = "Bonjour") {
    return message + ", " + nom + " !";
}

console.log(saluer("Jean"));           // Bonjour, Jean !
console.log(saluer("Marie", "Salut")); // Salut, Marie !
```

### Expressions fléchées (Arrow functions)

```javascript
// Fonction classique
function additionner(a, b) {
    return a + b;
}

// Expression fléchée équivalente
const additionner = (a, b) => a + b;

console.log(additionner(5, 3));  // 8
```

---

## 2. Les tableaux en JavaScript

### Création et accès

```javascript
let fruits = ["pomme", "banane", "cerise"];

// Accès (index à partir de 0)
console.log(fruits[0]);  // pomme

// Ajout
fruits.push("datte");    // ajoute à la fin

// Suppression du dernier élément
fruits.pop();            // retire le dernier élément

// Longueur
console.log(fruits.length);  // 4
```

---

## 3. Parcourir un tableau

### Boucle `forEach`

```javascript
let fruits = ["pomme", "banane", "cerise"];

fruits.forEach(function(fruit) {
    console.log(fruit);
});

// Avec une fonction fléchée
fruits.forEach(fruit => console.log(fruit));
```

### Boucle `for-of`

```javascript
for (let fruit of fruits) {
    console.log(fruit);
}
```

---

## 4. Méthodes utiles des tableaux

| Méthode | Rôle | Exemple |
|---------|------|---------|
| `map()` | Transforme chaque élément | `nombres.map(n => n * 2)` |
| `filter()` | Filtre les éléments | `nombres.filter(n => n > 5)` |
| `reduce()` | Réduit à une seule valeur | `nombres.reduce((acc, n) => acc + n, 0)` |
| `find()` | Trouve le premier élément | `nombres.find(n => n > 10)` |
| `includes()` | Vérifie l'existence | `fruits.includes("pomme")` |
| `sort()` | Trie le tableau | `fruits.sort()` |
| `reverse()` | Inverse l'ordre | `fruits.reverse()` |
| `push()` / `pop()` | Ajoute/retire à la fin | `fruits.push("kiwi")` / `fruits.pop()` |
| `shift()` / `unshift()` | Retire/ajoute au début | `fruits.shift()` / `fruits.unshift("kiwi")` |

---

## 7. Exercices

### Exercice guidé

Voir le dossier `exercice-guide/`. Vous y trouverez un énoncé pas à pas pour manipuler les fonctions et tableaux en JavaScript.

### Exercice libre

Voir le dossier `exercice-libre/`. Énoncé autonome pour pratiquer les fonctions et tableaux.

---
