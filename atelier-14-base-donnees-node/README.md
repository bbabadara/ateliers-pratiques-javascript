# Atelier 14 — Base de données avec Node.js

## Objectifs

À la fin de cet atelier, vous serez capable de :

1. Comprendre le concept de base de données avec Node.js ;
2. Utiliser SQLite avec le module `better-sqlite3` ;
3. Créer des tables et insérer des données ;
4. Effectuer des requêtes SELECT, INSERT, UPDATE, DELETE ;
5. Intégrer une base de données dans une application Express.

---

## 1. Pourquoi une base de données avec Node.js ?

Jusqu'à présent, nous stockions les données en mémoire (tableaux JavaScript). Cela signifie que les données sont perdues à chaque redémarrage du serveur. Une base de données permet de persister les données.

---

## 2. Installation de SQLite

```bash
npm install better-sqlite3
```

---

## 3. Créer une base de données et des tables

```javascript
const Database = require('better-sqlite3');
const db = new Database('bibliotheque.db');

// Créer la table livres
db.exec(`
    CREATE TABLE IF NOT EXISTS livres (
        id INTEGER PRIMARY KEY AUTOINCREMENT,
        titre TEXT NOT NULL,
        auteur TEXT NOT NULL,
        quantite INTEGER DEFAULT 0
    )
`);
```

---

## 4. Opérations CRUD

```javascript
// INSERT
const stmt = db.prepare('INSERT INTO livres (titre, auteur, quantite) VALUES (?, ?, ?)');
stmt.run('1984', 'George Orwell', 5);

// SELECT
const tousLesLivres = db.prepare('SELECT * FROM livres').all();
console.log(tousLesLivres);

// SELECT avec paramètre
const livreParId = db.prepare('SELECT * FROM livres WHERE id = ?');
const livre = livreParId.get(1);
console.log(livre);

// UPDATE
const stmtUpdate = db.prepare('UPDATE livres SET quantite = ? WHERE id = ?');
stmtUpdate.run(3, 1);

// DELETE
const stmtDelete = db.prepare('DELETE FROM livres WHERE id = ?');
stmtDelete.run(1);

// Fermer la base de données
db.close();
```

---

## 5. Intégration avec Express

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

// Route GET tous les livres
app.get('/livres', (req, res) => {
    const livres = db.prepare('SELECT * FROM livres').all();
    res.json(livres);
});

// Route POST ajouter un livre
app.post('/livres', (req, res) => {
    const { titre, auteur, quantite } = req.body;
    const stmt = db.prepare('INSERT INTO livres (titre, auteur, quantite) VALUES (?, ?, ?)');
    const info = stmt.run(titre, auteur, quantite);
    res.json({ id: info.lastInsertRowid, titre, auteur, quantite });
});

app.listen(3000, () => {
    console.log('Serveur démarré sur http://localhost:3000');
});
```

---

## 7. Exercices

### Exercice guidé

Voir le dossier `exercice-guide/`. Vous y trouverez un énoncé pas à pas pour intégrer une base de données SQLite avec Express.

### Exercice libre

Voir le dossier `exercice-libre/`. Énoncé autonome pour pratiquer la base de données avec Node.js.

---
