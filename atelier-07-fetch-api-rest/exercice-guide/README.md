# Exercice guidé — Liste d'articles depuis une API

## Énoncé

Écrivez un programme JavaScript qui charge et affiche une liste d'articles depuis une API publique.

## Ce que vous devez faire

1. Créez un fichier `index.html` avec un conteneur `<div id="listeArticles"></div>`.
2. Écrivez du JavaScript qui :
   - Utilise `fetch()` pour récupérer des articles depuis `https://jsonplaceholder.typicode.com/posts`
   - Convertit la réponse en JSON avec `response.json()`
   - Affiche les 5 premiers articles dans le conteneur
   - Gère les erreurs avec `try/catch`

## Squelette à compléter

```html
<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <title>Liste d'articles</title>
</head>
<body>
    <h1>Articles récents</h1>
    <div id="listeArticles"></div>
    
    <script>
        // TODO 1 : Écrire une fonction async chargerArticles()
        
        // TODO 2 : À l'intérieur, utiliser fetch() pour récupérer les articles
        
        // TODO 3 : Vérifier si la réponse est OK (reponse.ok)
        
        // TODO 4 : Convertir en JSON avec reponse.json()
        
        // TODO 5 : Afficher les 5 premiers articles dans le div #listeArticles
        
        // TODO 6 : Gérer les erreurs avec try/catch
        
        // TODO 7 : Appeler la fonction chargerArticles()
    </script>
</body>
</html>
```

## Résultat attendu

La page affiche les titres des 5 premiers articles de l'API JSONPlaceholder.

## Vérification

Ouvrez le fichier `index.html` dans votre navigateur et ouvrez la console pour voir les articles chargés.

---
