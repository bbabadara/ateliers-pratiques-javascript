# Exercice guidé — Liste de tâches avec React

## Énoncé

Créez une application de liste de tâches (Todo List) avec React.

## Ce que vous devez faire

1. Créez un projet React avec Vite : `npm create vite@latest mon-app -- --template react`.
2. Installez les dépendances : `npm install`.
3. Créez un composant `TodoList.jsx` qui :
   - Affiche une liste de tâches.
   - Permet d'ajouter une nouvelle tâche via un formulaire.
   - Permet de supprimer une tâche.
   - Marque une tâche comme terminée.
4. Affichez le composant dans `App.jsx`.

## Squelette à compléter

```jsx
// src/components/TodoList.jsx
import React, { useState } from 'react';

function TodoList() {
    // TODO 1 : État pour la liste des tâches
    
    // TODO 2 : État pour la valeur du champ de saisie
    
    // TODO 3 : Fonction pour ajouter une tâche
    
    // TODO 4 : Fonction pour supprimer une tâche
    
    // TODO 5 : Fonction pour basculer le statut terminé/non terminé
    
    return (
        <div>
            <h1>Ma liste de tâches</h1>
            
            <form onSubmit={/* TODO 5 : Gérer la soumission du formulaire */}>
                <input
                    type="text"
                    value={/* TODO 6 : Valeur du champ */}
                    onChange={/* TODO 7 : Mettre à jour la valeur du champ */}
                    placeholder="Nouvelle tâche..."
                />
                <button type="submit">Ajouter</button>
            </form>
            
            <ul>
                {/* TODO 8 : Mapper la liste des tâches et afficher chaque tâche */}
            </ul>
        </div>
    );
}

export default TodoList;
```

## Résultat attendu

L'utilisateur peut ajouter des tâches, les marquer comme terminées et les supprimer.

## Vérification

Lancez le serveur avec `npm run dev` et ouvrez `http://localhost:5173` dans votre navigateur.

---
