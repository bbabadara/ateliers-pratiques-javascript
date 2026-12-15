# Atelier 13 — Node.js et Express

## Objectifs

À la fin de cet atelier, vous serez capable de :

1. Comprendre ce qu'est Node.js et comment il diffère du JavaScript navigateur ;
2. Installer Node.js et npm ;
3. Créer un serveur HTTP basique avec Node.js ;
4. Utiliser Express pour créer un serveur web avec des routes ;
5. Utiliser les middlewares pour traiter les requêtes ;
6. Servir des fichiers statiques.

---

## 1. Qu'est-ce que Node.js ?

Node.js est un environnement d'exécution JavaScript côté serveur basé sur le moteur V8 de Chrome. Il permet d'exécuter du JavaScript en dehors du navigateur.

---

## 2. Installation

```bash
# Télécharger et installer Node.js depuis https://nodejs.org/
# Vérifier l'installation
node --version
npm --version
```

---

## 3. Premier serveur HTTP avec Node.js

```javascript
// serveur.js
const http = require('http');

const serveur = http.createServer((requete, reponse) => {
    reponse.writeHead(200, { 'Content-Type': 'text/plain' });
    reponse.end('Bonjour depuis Node.js !');
});

serveur.listen(3000, () => {
    console.log('Serveur démarré sur http://localhost:3000');
});
```

Lancez avec : `node serveur.js`

---

## 4. Express — Framework web pour Node.js

Express simplifie la création de serveurs web et d'API.

```javascript
// serveur.js
const express = require('express');
const app = express();

// Middleware pour parser le JSON
app.use(express.json());

// Route GET
app.get('/', (req, res) => {
    res.send('Bienvenue sur mon serveur Express !');
});

// Route avec paramètre
app.get('/utilisateur/:id', (req, res) => {
    res.send(`Utilisateur ${req.params.id}`);
});

// Démarrer le serveur
app.listen(3000, () => {
    console.log('Serveur démarré sur http://localhost:3000');
});
```

---

## 4. Middlewares

Les middlewares sont des fonctions qui ont accès à l'objet de requête (req), à l'objet de réponse (res) et à la fonction suivante dans le cycle requête-réponse.

```javascript
// Middleware de journalisation
app.use((req, res, next) => {
    console.log(`${req.method} ${req.url} - ${new Date().toISOString()}`);
    next();
});
```

---

## 7. Exercices

### Exercice guidé

Voir le dossier `exercice-guide/`. Vous y trouverez un énoncé pas à pas pour créer un serveur Express avec des routes.

### Exercice libre

Voir le dossier `exercice-libre/`. Énoncé autonome pour pratiquer Node.js et Express.

---
