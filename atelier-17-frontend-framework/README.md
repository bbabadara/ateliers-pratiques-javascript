# Atelier 17 — Frontend framework

## Objectifs

À la fin de cet atelier, vous serez capable de :

1. Comprendre le concept de composant dans un framework frontend ;
2. Créer des composants réutilisables ;
3. Gérer l'état d'une application (state) ;
4. Utiliser des props pour passer des données entre composants ;
5. Créer une interface utilisateur dynamique avec un framework moderne.

---

## 1. Choisir un framework frontend

Pour cet atelier, nous utiliserons **React** (le framework frontend le plus populaire) ou une alternative légère comme **Preact** ou **Vue.js**. Les concepts sont similaires d'un framework à l'autre.

### Installation avec React

```bash
npx create-react-app mon-app
cd mon-app
npm start
```

Ou avec Vite (plus rapide) :

```bash
npm create vite@latest mon-app -- --template react
cd mon-app
npm install
npm run dev
```

---

## 2. Créer un composant

```jsx
// Bonjour.jsx
import React from 'react';

function Bonjour({ nom }) {
    return (
        <div>
            <h1>Bonjour, {nom} !</h1>
        </div>
    );
}

export default Bonjour;
```

---

## 3. Gérer l'état avec useState

```javascript
import React, { useState } from 'react';

function Compteur() {
    const [compteur, setCompteur] = useState(0);

    return (
        <div>
            <p>Compteur : {compteur}</p>
            <button onClick={() => setCompteur(compteur + 1)}>
                +1
            </button>
        </div>
    );
}
```

---

## 4. Exercices

### Exercice guidé

Voir le dossier `exercice-guide/`. Vous y trouverez un énoncé pas à pas pour créer une application avec React.

### Exercice libre

Voir le dossier `exercice-libre/`. Énoncé autonome pour pratiquer le framework frontend.

---
