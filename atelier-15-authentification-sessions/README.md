# Atelier 15 — Authentification et sessions

## Objectifs

À la fin de cet atelier, vous serez capable de :

1. Comprendre le concept d'authentification et de session ;
2. Utiliser `express-session` pour gérer les sessions ;
3. Hacher les mots de passe avec `bcrypt` ;
4. Créer des routes d'inscription et de connexion ;
5. Protéger certaines routes avec un middleware d'authentification ;
6. Comprendre les tokens JWT (optionnel).

---

## 1. L'authentification

L'authentification permet de vérifier l'identité d'un utilisateur. Elle se compose généralement de :
- Un identifiant (email ou nom d'utilisateur).
- Un mot de passe.

---

## 2. Installation des dépendances

```bash
npm install express express-session bcrypt
```

---

## 3. Hachage des mots de passe avec bcrypt

```javascript
const bcrypt = require('bcrypt');

// Hacher un mot de passe
const motDePasse = 'monSuperMotDePasse123';
const saltRounds = 10;

bcrypt.hash(motDePasse, saltRounds, (erreur, hache) => {
    console.log('Hache :', hache);
});

// Vérifier un mot de passe
bcrypt.compare(motDePasse, hache, (erreur, resultat) => {
    if (resultat) {
        console.log('Mot de passe correct !');
    } else {
        console.log('Mot de passe incorrect.');
    }
});
```

---

## 4. Sessions avec express-session

```javascript
const session = require('express-session');

app.use(session({
    secret: 'maCleSecrete',
    resave: false,
    saveUninitialized: true,
    cookie: { secure: false } // Mettre à true en production avec HTTPS
}));
```

---

## 5. Middleware d'authentification

```javascript
function estConnecte(req, res, next) {
    if (req.session.utilisateur) {
        next(); // L'utilisateur est connecté, on passe à la suite
    } else {
        res.status(401).json({ erreur: 'Non authentifié' });
    }
}

// Utilisation
app.get('/profil', estConnecte, (req, res) => {
    res.json({ message: 'Bienvenue ' + req.session.utilisateur.nom });
});
```

---

## 7. Exercices

### Exercice guidé

Voir le dossier `exercice-guide/`. Vous y trouverez un énoncé pas à pas pour créer un système d'authentification avec Express.

### Exercice libre

Voir le dossier `exercice-libre/`. Énoncé autonome pour pratiquer l'authentification.

---
