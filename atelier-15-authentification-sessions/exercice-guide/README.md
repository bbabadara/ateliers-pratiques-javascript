# Exercice guidé — Système d'authentification avec Express

## Énoncé

Créez un système d'authentification simple avec Express, bcrypt et express-session.

## Ce que vous devez faire

1. Initialisez un projet Node.js avec `npm init -y`.
2. Installez les dépendances : `npm install express express-session bcrypt`.
3. Créez un fichier `serveur.js` qui :
   - Définit une route POST `/inscription` qui hache le mot de passe et stocke l'utilisateur.
   - Définit une route POST `/connexion` qui vérifie le mot de passe et crée une session.
   - Définit une route GET `/profil` protégée par un middleware d'authentification.
   - Définit une route GET `/deconnexion` qui détruit la session.

## Squelette à compléter

```javascript
const express = require('express');
const bcrypt = require('bcrypt');
const session = require('express-session');

const app = express();
app.use(express.json());

app.use(session({
    secret: 'maCleSecrete',
    resave: false,
    saveUninitialized: true
}));

// TODO 1 : Stocker les utilisateurs dans un tableau ou un objet

// TODO 2 : Route POST /inscription - hacher le mot de passe et stocker l'utilisateur

// TODO 3 : Route POST /connexion - vérifier le mot de passe et créer une session

// TODO 4 : Middleware estConnecte pour protéger les routes

// TODO 5 : Route GET /profil protégée

// TODO 6 : Route GET /deconnexion

app.listen(3000, () => {
    console.log('Serveur démarré sur http://localhost:3000');
});
```

## Résultat attendu

```
POST http://localhost:3000/inscription
Body: {"nom": "Jean", "email": "jean@example.com", "motDePasse": "monSecret"}
→ {"message": "Utilisateur inscrit avec succès"}

POST http://localhost:3000/connexion
Body: {"email": "jean@example.com", "motDePasse": "monSecret"}
→ {"message": "Connexion réussie"}

GET http://localhost:3000/profil
→ {"message": "Bienvenue Jean"}
```

## Vérification

Lancez le serveur avec `node serveur.js` et testez les endpoints avec votre navigateur ou curl.

---
