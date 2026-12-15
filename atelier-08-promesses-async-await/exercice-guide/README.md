# Exercice guidé — Chargement de données avec async/await

## Énoncé

Écrivez un programme JavaScript qui charge des données depuis plusieurs endpoints d'une API en utilisant `async/await` et `Promise.all()`.

## Ce que vous devez faire

1. Écrivez une fonction `chargerDonnees()` async qui :
   - Récupère les données de `https://jsonplaceholder.typicode.com/posts/1`
   - Récupère les données de `https://jsonplaceholder.typicode.com/posts/2`
   - Utilise `Promise.all()` pour exécuter les deux requêtes en parallèle
   - Affiche les titres des deux articles
   - Gère les erreurs avec `try/catch`

## Squelette à compléter

```javascript
// TODO 1 : Écrire une fonction async chargerDonnees()

async function chargerDonnees() {
    try {
        // TODO 2 : Récupérer le premier article avec fetch()
        
        // TODO 3 : Récupérer le deuxième article avec fetch()
        
        // TODO 4 : Utiliser Promise.all() pour attendre les deux requêtes
        
        // TODO 5 : Convertir les réponses en JSON
        
        // TODO 6 : Afficher les titres des deux articles
        
    } catch (erreur) {
        // TODO 7 : Gérer l'erreur
        console.error('Erreur :', erreur);
    }
}

// TODO 8 : Appeler la fonction chargerDonnees()
```

## Résultat attendu

```
Article 1 : sunt aut facere repellat provident occaecati excepturi optio reprehenderit
Article 2 : qui est esse
```

## Vérification

Ouvrez le fichier JavaScript dans votre navigateur (ou exécutez avec `node`) et ouvrez la console pour voir les résultats.

---
