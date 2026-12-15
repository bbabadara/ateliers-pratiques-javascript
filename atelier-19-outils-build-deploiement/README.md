# Atelier 19 — Outils de build et déploiement

## Objectifs

À la fin de cet atelier, vous serez capable de :

1. Comprendre le rôle d'un outil de build (bundler) ;
2. Utiliser Vite pour construire un projet frontend ;
3. Comprendre le processus de build (minification, bundling, tree-shaking) ;
4. Déployer une application sur un hébergement statique (Netlify, Vercel, GitHub Pages) ;
5. Comprendre les variables d'environnement.

---

## 1. Qu'est-ce qu'un outil de build ?

Un outil de build (bundler) comme Vite ou Webpack permet de :
- Regrouper plusieurs fichiers JavaScript en un seul fichier optimisé.
- Minifier le code pour réduire sa taille.
- Transpiler le code moderne (ES6+) en code compatible avec les anciens navigateurs (Babel).
- Optimiser les images et autres ressources.

---

## 2. Utiliser Vite

Vite est un outil de build moderne et rapide pour les applications frontend.

### Créer un projet avec Vite

```bash
npm create vite@latest mon-app -- --template react
cd mon-app
npm install
npm run dev
```

### Construire pour la production

```bash
npm run build
```

Cela génère un dossier `dist` avec les fichiers optimisés prêts à être déployés.

---

## 3. Déployer sur Netlify

1. Poussez votre code sur GitHub.
2. Connectez votre compte GitHub à Netlify.
3. Sélectionnez votre dépôt.
4. Configurez les paramètres de build (`npm run build`, dossier `dist`).
5. Cliquez sur "Déployer".

---

## 4. Variables d'environnement

Les variables d'environnement permettent de configurer l'application selon l'environnement (développement, production).

```javascript
// .env
VITE_API_URL=https://api.mon-app.com

// Dans le code
const apiUrl = import.meta.env.VITE_API_URL;
```

---

## 7. Exercices

### Exercice guidé

Voir le dossier `exercice-guide/`. Vous y trouverez un énoncé pas à pas pour construire et déployer une application avec Vite.

### Exercice libre

Voir le dossier `exercice-libre/`. Énoncé autonome pour pratiquer le build et le déploiement.

---
