# Atelier 10 — Stockage local

## Objectifs

À la fin de cet atelier, vous serez capable de :

1. Comprendre la différence entre `localStorage` et `sessionStorage` ;
2. Enregistrer et récupérer des données dans le `localStorage` ;
3. Supprimer des données du `localStorage` ;
4. Stocker et récupérer des objets avec `JSON.stringify()` et `JSON.parse()` ;
5. Utiliser les événements de stockage (`storage` event).

---

## 1. Le Web Storage API

Le Web Storage API permet de stocker des données de manière persistante dans le navigateur.

| Méthode | Durée de vie | Capacité | Partagé entre onglets |
|---------|-------------|----------|----------------------|
| `localStorage` | Persistant (ne expire jamais) | ~5 Mo | Oui |
| `sessionStorage` | Durée de la session (onglet) | ~5 Mo | Non (uniquement l'onglet actuel) |

---

## 2. Utiliser localStorage

```javascript
// Stocker une valeur
localStorage.setItem('cle', 'valeur');

// Récupérer une valeur
let valeur = localStorage.getItem('cle');

// Supprimer une valeur
localStorage.removeItem('cle');

// Supprimer tout
localStorage.clear();

// Nombre d'éléments
console.log(localStorage.length);
```

---

## 3. Stocker des objets

Comme `localStorage` ne stocke que des chaînes de caractères, utilisez `JSON.stringify()` et `JSON.parse()` :

```javascript
let utilisateur = { nom: "Dupont", prenom: "Jean", age: 30 };

// Stocker
localStorage.setItem('utilisateur', JSON.stringify(utilisateur));

// Récupérer
let utilisateurStockage = JSON.parse(localStorage.getItem('utilisateur'));
console.log(utilisateurStockage.nom);  // "Dupont"
```

---

## 7. Exercices

### Exercice guidé

Voir le dossier `exercice-guide/`. Vous y trouverez un énoncé pas à pas pour manipuler le localStorage en JavaScript.

### Exercice libre

Voir le dossier `exercice-libre/`. Énoncé autonome pour pratiquer le stockage local.

---
