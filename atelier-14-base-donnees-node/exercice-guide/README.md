# Exercice guidé — Gestion de livres avec SQLite

## Énoncé

Créez une application Express qui gère une bibliothèque de livres avec une base de données SQLite.

## Ce que vous devez faire

1. Initialisez un projet Node.js avec `npm init -y`.
2. Installez Express et better-sqlite3 : `npm install express better-sqlite3`.
3. Créez un fichier `serveur.js` qui :
   - Crée une base de données SQLite avec une table `livres`.
   - Définit une route GET `/livres` qui retourne tous les livres.
   - Définit une route POST `/livres` qui ajoute un livre.
   - Démarre le serveur sur le port 3000.

## Squelette à compléter

```javascript
const express = require('express');
const Database = require('better-sqlite3');

const app = express();
app.use(express.json());

// TODO 1 : Créer la base de données SQLite et la table livres

// TODO 2 : Route GET /livres qui retourne tous les livres

// TODO 3 : Route POST /livres qui ajoute un livre

app.listen(3000, () => {
    console.log('Serveur démarré sur http://localhost:3000');
});
```

## Résultat attendu

```
GET http://localhost:3000/livres  → [{"id":1,"titre":"1984","auteur":"George Orwell","quantite":5}, ...]

POST http://localhost:3000/livres 
Body: {"titre":"Le Petit Prince","auteur":"Antoine de Saint-Exupéry","quantite":3}
→ {"id":2,"titre":"Le Petit Prince","auteur":"Antoine de Saint-Exupéry","quantite":3}
```

## Vérification

Lancez le serveur avec `node serveur.js` et testez les endpoints avec votre navigateur ou curl.

---
