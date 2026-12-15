# Atelier 02 — Structures de contrôle

## Objectifs

À la fin de cet atelier, vous serez capable de :

1. Utiliser les instructions conditionnelles `if / else if / else` ;
2. Utiliser l'instruction `switch` ;
3. Écrire des boucles `for`, `while` et `do-while` ;
4. Utiliser `break` et `continue` pour contrôler une boucle ;
5. Parcourir des tableaux avec `forEach`, `for...of` et `for...in` ;
6. Imbriquer des conditions et des boucles.

---

## 1. Instruction conditionnelle `if / else if / else`

```javascript
let age = 20;

if (age < 18) {
    console.log("Mineur");
} else if (age < 65) {
    console.log("Adulte");
} else {
    console.log("Senior");
}
```

### Règles

- Seule la première condition vraie est exécutée.
- Si aucune condition n'est vraie, le bloc `else` (s'il existe) est exécuté.
- Les accolades `{ }` sont obligatoires si le bloc contient plusieurs instructions.

---

## 2. Instruction `switch`

```javascript
let jour = 3;

switch (jour) {
    case 1:
        console.log("Lundi");
        break;
    case 2:
        console.log("Mardi");
        break;
    case 3:
        console.log("Mercredi");
        break;
    default:
        console.log("Jour inconnu");
        break;
}
```

### Règles importantes

- `break` sort du `switch`. Sans `break`, l'exécution "glisse" vers le cas suivant (**fall-through**).
- `default` est optionnel.
- On peut utiliser `switch` sur des nombres et des chaînes de caractères.

---

## 3. Boucle `for`

Idéale quand on connaît le nombre d'itérations.

```javascript
for (let i = 1; i <= 5; i++) {
    console.log("Numéro : " + i);
}
```

---

## 4. Boucle `for-of`

Idéale pour parcourir un tableau ou une collection itérable.

```javascript
let fruits = ["pomme", "banane", "cerise"];

for (let fruit of fruits) {
    console.log(fruit);
}
```

---

## 5. Boucle `for-in`

Idéale pour parcourir les clés d'un objet.

```javascript
let personne = { nom: "Dupont", prenom: "Jean", age: 30 };

for (let cle in personne) {
    console.log(cle + " : " + personne[cle]);
}
```

---

## 6. Boucle `while` et `do-while`

```javascript
// Boucle while
let compteur = 0;
while (compteur < 5) {
    console.log("Compteur : " + compteur);
    compteur++;
}

// Boucle do-while (s'exécute au moins une fois)
let saisie;
do {
    saisie = prompt("Entrez un nombre positif :");
} while (saisie < 0);
```

---

## 7. `break` et `continue`

- `break` : sort immédiatement d'une boucle (ou d'un `switch`) ;
- `continue` : saute le reste de l'itération actuelle et passe à la suivante.

```javascript
for (let i = 1; i <= 10; i++) {
    if (i === 5) {
        continue; // saute l'affichage du 5
    }
    if (i === 8) {
        break;    // s'arrête complètement à 8
    }
    console.log(i);
}
// Affiche : 1 2 3 4 6 7
```

---

## 7. Exercices

### Exercice guidé

Voir le dossier `exercice-guide/`. Vous y trouverez un énoncé pas à pas pour manipuler les structures de contrôle en JavaScript.

### Exercice libre

Voir le dossier `exercice-libre/`. Énoncé autonome pour pratiquer les boucles et conditions.

---
