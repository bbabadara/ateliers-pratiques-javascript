# Exercice guidé — Déployer une application React avec Vite

## Énoncé

Créez une application React avec Vite, construisez-la pour la production et déployez-la sur Netlify.

## Ce que vous devez faire

1. Créez un projet React avec Vite : `npm create vite@latest mon-app -- --template react`.
2. Installez les dépendances : `npm install`.
3. Lancez le serveur de développement : `npm run dev`.
4. Construisez l'application pour la production : `npm run build`.
5. Déployez sur Netlify (ou un autre service d'hébergement statique).

## Étapes détaillées

### 1. Créer le projet

```bash
npm create vite@latest mon-app -- --template react
cd mon-app
npm install
npm run dev
```

Ouvrez `http://localhost:5173` dans votre navigateur.

### 2. Construire pour la production

```bash
npm run build
```

Cela génère un dossier `dist` avec les fichiers optimisés.

### 3. Déployer sur Netlify

1. Poussez votre code sur GitHub.
2. Allez sur https://app.netlify.com/ et connectez-vous avec GitHub.
3. Cliquez sur "Add new site" > "Import from Git".
4. Sélectionnez votre dépôt.
5. Configurez les paramètres de build :
   - Build command : `npm run build`
   - Publish directory : `dist`
6. Cliquez sur "Deploy site".

## Résultat attendu

Votre application est accessible en ligne via une URL fournie par Netlify (ex: `https://mon-app-vite.netlify.app`).

## Vérification

Ouvrez l'URL de déploiement dans votre navigateur et vérifiez que l'application fonctionne correctement.

---
