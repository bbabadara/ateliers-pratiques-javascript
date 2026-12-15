# Exercice guidé — API REST complète : Gestion de bibliothèque

## Énoncé

Créez une API REST complète pour gérer une bibliothèque de livres avec Express et SQLite.

## Ce que vous devez faire

1. Initialisez un projet Node.js avec `npm init -y`.
2. Installez Express et better-sqlite3 : `npm install express better-sqlite3`.
3. Créez un fichier `serveur.js` qui implémente :
   - Une base de données SQLite avec une table `livres`.
   - Toutes les routes CRUD pour les livres.
   - La validation des données d'entrée.
   - Des codes HTTP appropriés.

## Routes à implémenter

| Méthode | URL | Rôle |
|---------|-----|------|
| GET | `/api/livres` | Liste tous les livres |
| GET | `/api/livres/:id` | Récupère un livre par ID |
| POST | `/api/livres` | Crée un livre |
| PUT | `/api/livres/:id` | Met à jour un livre |
| DELETE | `/api/livres/:id` | Supprime un livre |

## Squelette à compléter

```javascript
const express = require('express');
const Database = require('better-sqlite3');

const app = express();
app.use(express.json());

const db = new Database('bibliotheque.db');

// Initialiser la base de données
db.exec(`
    CREATE TABLE IF NOT EXISTS livres (
        id INTEGER PRIMARY KEY AUTOINCREMENT,
        titre TEXT NOT NULL,
        auteur TEXT NOT NULL,
        quantite INTEGER DEFAULT 0
    )
`);

// TODO 1 : Route GET /api/livres - Liste tous les livres

// TODO 2 : Route GET /api/livres/:id - Récupère un livre par ID (404 si introuvable)

// TODO 3 : Route POST /api/livres - Crée un livre (valider que titre et auteur sont présents)

// TODO 4 : Route PUT /api/livres/:id - Met à jour un livre (404 si introuvable)

// TODO 5 : Route DELETE /api/livres/:id - Supprime un livre (404 si introuvable)

app.listen(3000, () => {
    console.log('Serveur démarré sur http://localhost:3000');
});
```

## Résultat attendu

```
GET http://localhost:3000/api/livres
→ [{"id":1,"titre":"1984","auteur":"George Orwell","quantite":5}, ...]

POST http://localhost:3000/api/livres
Body: {"titre":"Le Petit Prince","auteur":"Antoine de Saint-Exupéry","quantite":3}
→ {"id":2,"titre":"Le Petit Prince","auteur":"Antoine de Saint-Exupéry","quantite":3}
```

## Vérification

Lancez le serveur avec `node serveur.js` et testez les endpoints avec votre navigateur ou curl.

---
