# Cours JavaScript — Des fondamentaux au full-stack (Frontend & Backend)

🔗 **Dépôt GitHub :** [bbabadara/ateliers-pratiques-javascript](https://github.com/bbabadara/ateliers-pratiques-javascript) (public)

Apprenez la programmation **JavaScript** pas à pas, du navigateur au serveur, en passant par l'architecture modulaire, les applications à page unique (Single Page Application) et les frameworks frontend et backend.

## Prérequis

- Un navigateur web moderne (Chrome, Firefox, Edge, Safari)
- Un éditeur de texte (VS Code recommandé)
- Node.js 18+ (pour les ateliers backend et outils de build)
- Connaissances de base en HTML/CSS (recommandé)

## Philosophie du cours

1. **Fondamentaux JavaScript** (ateliers 00 → 04) : variables, types, opérateurs, structures de contrôle, fonctions, tableaux, objets, JSON
2. **DOM et événements** (ateliers 05 → 06) : manipulation du DOM, événements utilisateur
3. **Web et réseau** (ateliers 07 → 08) : fetch, promesses, async/await, API REST
4. **Architecture modulaire** (atelier 09) : modules ES6+, imports/exports
5. **Stockage et SPA** (ateliers 10 → 11) : localStorage, sessionStorage, routeur maison, application à page unique
6. **Backend Node.js** (ateliers 13 → 16) : Node.js, Express, base de données, authentification, API REST complète
7. **Frontend framework et tests** (ateliers 17 → 19) : framework frontend, tests unitaires, outils de build
8. **Projet final** (atelier 20) : application full-stack complète

## Comment utiliser ce cours

1. Ouvrez le **portail** : `index.html` dans votre navigateur.
2. Suivez les ateliers **dans l'ordre** (00 → 20).
3. Chaque atelier contient :
   - **`README.md`** : le cours détaillé avec des exemples de code JavaScript commentés.
   - **`exercice-guide/`** : un énoncé pas à pas avec du code à compléter.
   - **`exercice-libre/`** : un énoncé autonome sans guide.
4. Les ateliers 13+ nécessitent Node.js installé.

## Sommaire des ateliers

| # | Atelier | Thème | Environnement |
|---|---------|-------|---------------|
| 00 | Installation et premier script | `console.log`, variables, alert | Navigateur / Node |
| 01 | Variables, types et opérateurs | `let`, `const`, `var`, types, casts | Navigateur / Node |
| 02 | Structures de contrôle | `if/else`, `switch`, boucles | Navigateur / Node |
| 03 | Fonctions et tableaux | `function`, `arrow functions`, `array`, `map`, `filter` | Navigateur / Node |
| 04 | Objets et JSON | Objets, `JSON.stringify`, `JSON.parse` | Navigateur / Node |
| 05 | DOM et manipulation HTML | `document.getElementById`, `createElement`, `innerHTML` | Navigateur |
| 06 | Événements et interactions | `addEventListener`, clic, saisie, formulaire | Navigateur |
| 07 | Requêtes HTTP et fetch | `fetch`, API REST, JSON, codes HTTP | Navigateur |
| 08 | Promesses et async/await | `Promise`, `async/await`, gestion d'erreurs | Navigateur / Node |
| 09 | Modules ES6+ | `import`, `export`, architecture modulaire | Navigateur / Node |
| 10 | Stockage local | `localStorage`, `sessionStorage`, cookies | Navigateur |
| 11 | Single Page Application (SPA) | Routeur maison, vues dynamiques | Navigateur |
| 12 | API REST côté client | Consommation d'API REST avec fetch | Navigateur |
| 13 | Node.js et Express | Serveur HTTP, routes, middlewares | Node.js |
| 14 | Base de données avec Node.js | SQLite / MongoDB, requêtes, modèles | Node.js |
| 15 | Authentification et sessions | `express-session`, JWT, mot de passe haché | Node.js |
| 16 | API REST complète | CRUD complet, validation, codes HTTP | Node.js |
| 17 | Frontend framework | Composants, état, props (React-like ou maison) | Navigateur / Node |
| 18 | Tests unitaires | `Jest` ou `Vitest`, tests de fonctions | Node.js |
| 19 | Outils de build et déploiement | `Vite`, `Webpack`, build, déploiement | Node.js |
| 20 | Projet final complet | Application full-stack complète | Navigateur + Node.js |

## Projet final

Le dossier `projet-final/` contient une application complète de **gestion de bibliothèque numérique** en full-stack JavaScript : frontend SPA, backend API REST Node.js/Express, base de données, authentification, CRUD complet.

## Exécuter un atelier

**Navigateur pur (ateliers 00 à 12) :**
Ouvrez simplement le fichier HTML dans votre navigateur.

**Node.js (ateliers 13 à 20) :**
```bash
# Dans le dossier de l'atelier
npm init -y
npm install express
node server.js
```

---
