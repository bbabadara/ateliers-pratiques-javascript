# 🏛️ Projet Final — Bibliothèque Numérique (JavaScript Full-Stack)

Ce projet final consiste à réaliser une application complète de gestion de bibliothèque numérique en **JavaScript full-stack** (frontend + backend).

## Objectifs

Produire une application web complète et fonctionnelle, avec une interface moderne (SPA) et une API REST backend (Node.js + Express).

## Architecture attendue

```
bibliotheque-js/
├── frontend/                 # Application frontend (React ou Vanilla JS)
│   ├── index.html
│   ├── src/
│   │   ├── main.js
│   │   ├── App.jsx
│   │   └── components/
│   ├── package.json
│   └── vite.config.js
├── backend/                  # API REST Node.js + Express
│   ├── server.js
│   ├── package.json
│   └── database.sqlite
├── README.md
└── .gitignore
```

## Fonctionnalités requises

| Domaine | Fonctionnalités |
|---------|-----------------|
| **Livres** | Lister, ajouter, modifier, supprimer, rechercher |
| **Emprunts** | Emprunter un livre, retourner un livre, consulter les emprunts en cours |
| **Utilisateurs** | S'inscrire, se connecter, consulter son profil |
| **Authentification** | Connexion/déconnexion, protection des routes |

## Règles métier

- Un utilisateur ne peut pas emprunter plus de 3 livres simultanément.
- Un livre indisponible (quantité = 0) ne peut pas être emprunté.
- Lors d'un retour, le livre redevient disponible.
- Seuls les utilisateurs connectés peuvent emprunter des livres.

## Technologies recommandées

| Couche | Technologie |
|--------|-------------|
| Frontend | React (ou Vanilla JS) + Vite |
| Backend | Node.js + Express |
| Base de données | SQLite (better-sqlite3) |
| Authentification | JWT ou express-session |
| Déploiement | Netlify (frontend) + Render/Railway (backend) |

## Architecture du projet

```
bibliotheque-js/
├── frontend/                 # Application React avec Vite
│   ├── src/
│   │   ├── components/       # Composants réutilisables
│   │   ├── App.jsx           # Composant principal
│   │   └── main.js           # Point d'entrée
│   ├── index.html
│   ├── package.json
│   └── vite.config.js
├── backend/                  # API REST Node.js + Express
│   ├── server.js             # Point d'entrée du serveur
│   ├── models/               # Modèles de données (SQLite)
│   ├── routes/               # Routes de l'API
│   ├── middleware/           # Middlewares (authentification, etc.)
│   ├── database.sqlite       # Base de données SQLite
│   ├── package.json
│   └── .env                  # Variables d'environnement
├── README.md                 # Documentation du projet
└── .gitignore                # Fichiers à ignorer par Git
```

## Livrable attendu

- Une application web complète, accessible via une URL publique.
- Tous les fichiers source du frontend et du backend.
- Une base de données fonctionnelle avec des données de test.
- Un fichier `README.md` à la racine du projet expliquant comment l'installer et l'utiliser.

## Étapes suggérées

1. Créez le backend avec Node.js, Express et SQLite.
2. Implémentez l'API REST (livres, emprunts, utilisateurs, authentification).
3. Créez le frontend avec React et Vite.
4. Connectez le frontend à l'API backend.
5. Déployez le frontend sur Netlify et le backend sur Render/Railway.
6. Testez l'application complète.

---

*Ce projet est l'aboutissement de votre parcours d'apprentissage JavaScript. Bon courage !*
