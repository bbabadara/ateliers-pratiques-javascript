# Atelier 04 — Objets et JSON

## Objectifs

À la fin de cet atelier, vous serez capable de :

1. Créer et manipuler des objets en JavaScript ;
2. Accéder et modifier les propriétés d'un objet ;
3. Ajouter et supprimer des propriétés dynamiquement ;
4. Utiliser `JSON.stringify()` et `JSON.parse()` pour sérialiser/désérialiser des objets ;
5. Comprendre la différence entre un objet et un tableau ;
6. Utiliser `Object.keys()`, `Object.values()`, `Object.entries()`.

---

## 1. Les objets en JavaScript

Un objet est une collection de paires clé-valeur.

### Création d'un objet

```javascript
// Syntaxe littérale (recommandée)
let livre = {
    titre: "1984",
    auteur: "George Orwell",
    annee: 1949,
    disponible: true
};

// Accès aux propriétés
console.log(livre.titre);      // "1984" (notation pointée)
console.log(livre["auteur"]);  // "George Orwell" (notation crochets)

// Modification
livre.titre = "Le Petit Prince";

// Ajout d'une propriété
livre.editeur = "Gallimard";

// Suppression d'une propriété
delete livre.disponible;
```

### Méthodes dans un objet

```javascript
let personne = {
    nom: "Dupont",
    prenom: "Jean",
    age: 30,
    direBonjour: function() {
        console.log("Bonjour, je m'appelle " + this.prenom + " " + this.nom);
    }
};

personne.direBonjour();  // Affiche : Bonjour, je m'appelle Jean Dupont.
```

### Méthodes raccourcies (ES6+)

```javascript
let personne = {
    nom: "Dupont",
    prenom: "Jean",
    age: 30,
    direBonjour() {
        console.log("Bonjour, je m'appelle " + this.prenom + " " + this.nom);
    }
};
```

---

## 2. JSON (JavaScript Object Notation)

JSON est un format d'échange de données basé sur la syntaxe des objets JavaScript.

### Convertir un objet en chaîne JSON

```javascript
let livre = {
    titre: "1984",
    auteur: "George Orwell",
    annee: 1949
};

let json = JSON.stringify(livre);
console.log(json);  // '{"titre":"1984","auteur":"George Orwell","annee":1949}'
```

### Convertir une chaîne JSON en objet

```javascript
let json = '{"titre":"1984","auteur":"George Orwell","annee":1949}';
let livre = JSON.parse(json);
console.log(livre.titre);  // "1984"
```

---

## 3. Méthodes utiles d'Object

| Méthode | Rôle | Exemple |
|---------|------|---------|
| `Object.keys(obj)` | Retourne les clés | `Object.keys({a:1, b:2})` → `["a", "b"]` |
| `Object.values(obj)` | Retourne les valeurs | `Object.values({a:1, b:2})` → `[1, 2]` |
| `Object.entries(obj)` | Retourne les paires [clé, valeur] | `Object.entries({a:1, b:2})` → `[["a",1],["b",2]]` |
| `Object.assign(obj1, obj2)` | Fusionne des objets | `Object.assign({}, obj1, obj2)` |

---

## 7. Exercices

### Exercice guidé

Voir le dossier `exercice-guide/`. Vous y trouverez un énoncé pas à pas pour manipuler des objets et du JSON en JavaScript.

### Exercice libre

Voir le dossier `exercice-libre/`. Énoncé autonome pour pratiquer les objets et le JSON.

---
