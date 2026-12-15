# Exercice guidé — Galerie d'images depuis une API

## Énoncé

Créez une page qui affiche une galerie d'images depuis une API REST.

## Ce que vous devez faire

1. Créez un fichier `index.html` avec un conteneur `<div id="galerie"></div>`.
2. Écrivez du JavaScript qui :
   - Utilise `fetch()` pour récupérer des images depuis `https://jsonplaceholder.typicode.com/photos`
   - Affiche les 10 premières images avec leur titre
   - Chaque image doit avoir une largeur limitée (ex: `style="max-width: 200px"`)
   - Gère les erreurs avec `try/catch`

## Squelette à compléter

```html
<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <title>Galerie d'images</title>
</head>
<body>
    <h1>Galerie d'images</h1>
    <div id="galerie"></div>
    
    <script>
        // TODO 1 : Écrire une fonction async chargerImages()
        
        // TODO 2 : Utiliser fetch() pour récupérer les images depuis l'API
        
        // TODO 3 : Vérifier si la réponse est OK (reponse.ok)
        
        // TODO 4 : Convertir en JSON avec reponse.json()
        
        // TODO 5 : Parcourir les 10 premières images et les afficher
        
        // TODO 6 : Gérer les erreurs avec try/catch
        
        // TODO 7 : Appeler la fonction chargerImages()
    </script>
</body>
</html>
```

## Résultat attendu

La page affiche les 10 premières images avec leurs titres depuis l'API JSONPlaceholder.

## Vérification

Ouvrez le fichier `index.html` dans votre navigateur et ouvrez la console pour voir les images chargées.

---
