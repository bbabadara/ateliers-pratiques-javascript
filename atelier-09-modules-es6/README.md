# Atelier 09 — Modules ES6+

## Objectifs

À la fin de cet atelier, vous serez capable de :

1. Comprendre le concept de modules en JavaScript ;
2. Utiliser `export` pour exporter des fonctions, classes et constantes ;
3. Utiliser `import` pour importer des modules ;
4. Créer des fichiers modulaires et les assembler ;
5. Comprendre la différence entre export nommé et export par défaut.

---

## 1. Les modules ES6+

Les modules permettent de diviser le code en plusieurs fichiers pour une meilleure organisation et réutilisabilité.

---

## 2. Export et import

### Export nommé

```javascript
// utils.js
export const PI = 3.14159;
export function additionner(a, b) {
    return a + b;
}
export function soustraire(a, b) {
    return a - b;
}
```

### Import nommé

```javascript
// main.js
import { PI, additionner } from './utils.js';

console.log(PI);                    // 3.14159
console.log(additionner(5, 3));     // 8
```

### Export par défaut

```javascript
// utils.js
export default function multiplier(a, b) {
    return a * b;
}
```

### Import par défaut

```javascript
// main.js
import multiplier from './utils.js';

console.log(multiplier(5, 3));      // 15
```

### Export et import combinés

```javascript
// utils.js
export { PI, additionner, soustraire };

// main.js
import { PI, additionner } from './utils.js';
```

---

## 3. Utilisation dans le navigateur

Pour utiliser les modules ES6+ dans le navigateur, il faut ajouter `type="module"` à la balise `<script>` :

```html
<script type="module" src="main.js"></script>
```

Ou directement dans le HTML :

```html
<script type="module">
    import { additionner } from './utils.js';
    console.log(additionner(5, 3));
</script>
```

> **Note :** Les modules ES6+ nécessitent un serveur web (ils ne fonctionnent pas en ouvrant directement le fichier HTML via `file:///`).

---

## 7. Exercices

### Exercice guidé

Voir le dossier `exercice-guide/`. Vous y trouverez un énoncé pas à pas pour créer des modules ES6+ en JavaScript.

### Exercice libre

Voir le dossier `exercice-libre/`. Énoncé autonome pour pratiquer les modules ES6+.

---
