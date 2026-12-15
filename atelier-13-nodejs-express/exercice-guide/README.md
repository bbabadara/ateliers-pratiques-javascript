# Exercice guidé — Serveur Express avec routes

## Énoncé

Créez un serveur Express avec plusieurs routes qui gèrent une liste de livres.

## Ce que vous devez faire

1. Initialisez un projet Node.js avec `npm init -y`.
2. Installez Express avec `npm install express`.
3. Créez un fichier `serveur.js` qui :
   - Importe Express et crée une application.
   - Utilise le middleware `express.json()`.
   - Définit une route GET `/` qui retourne "Bienvenue sur ma bibliothèque".
   - Définit une route GET `/livres` qui retourne une liste de livres en JSON.
   - Définit une route GET `/livres/:id` qui retourne un livre par son ID.
   - Démarre le serveur sur le port 3000.

## Squelette à compléter

```javascript
const express = require('express');
const app = express();

// Middleware pour parser le JSON
app.use(express.json());

// Données de test
const livres = [
    { id: 1, titre: '1984', auteur: 'George Orwell' },
    { id: 2, titre: 'Le Petit Prince', auteur: 'Antoine de Saint-Exupéry' },
    { id: 3, titre: 'Fondation', auteur: 'Isaac Asimov' }
];

// TODO 1 : Route GET / qui retourne "Bienvenue sur ma bibliothèque"

// TODO 2 : Route GET /livres qui retourne la liste complète

// TODO 3 : Route GET /livres/:id qui retourne un livre par son ID

// Démarrer le serveur
app.listen(3000, () => {
    console.log('Serveur démarré sur http://localhost:3000');
});
```

## Résultat attendu

```
GET http://localhost:3000/  → "Bienvenue sur ma bibliothèque"
GET http://localhost:3000/livres  → [{"id":1,"titre":"1984","auteur":"George Orwell"}, ...]
GET http://localhost:3000/livres/2  → {"id":2,"titre":"Le Petit Prince","auteur":"Antoine de Saint-Exupéry"}
```

## Vérification

Lancez le serveur avec `node serveur.js` et testez les endpoints avec votre navigateur ou curl.

---
