# Exercice guidé — Liste de tâches persistante

## Énoncé

Créez une liste de tâches qui sauvegarde les données dans le `localStorage`.

## Ce que vous devez faire

1. Créez un fichier `index.html` avec :
   - Un champ de saisie pour une tâche
   - Un bouton "Ajouter"
   - Une liste `<ul>` pour afficher les tâches
2. Écrivez du JavaScript qui :
   - Charge les tâches depuis le `localStorage` au chargement de la page
   - Ajoute une nouvelle tâche à la liste et au `localStorage` quand l'utilisateur clique sur "Ajouter"
   - Affiche toutes les tâches stockées
   - Permet de supprimer une tâche (du tableau et du `localStorage`)

## Squelette à compléter

```html
<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <title>Liste de tâches persistante</title>
</head>
<body>
    <h1>Ma liste de tâches</h1>
    
    <input type="text" id="nouvelleTache" placeholder="Entrez une tâche...">
    <button id="boutonAjouter">Ajouter</button>
    
    <ul id="listeTaches"></ul>
    
    <script>
        // TODO 1 : Sélectionner les éléments du DOM
        
        // TODO 2 : Charger les tâches depuis le localStorage au chargement
        
        // TODO 3 : Fonction pour afficher toutes les tâches
        
        // TODO 4 : Ajouter un écouteur sur le bouton "Ajouter"
        
        // TODO 5 : Dans l'écouteur, récupérer la valeur, l'ajouter au tableau et au localStorage
        
        // TODO 6 : Fonction pour supprimer une tâche (du tableau et du localStorage)
    </script>
</body>
</html>
```

## Résultat attendu

L'utilisateur peut ajouter des tâches, les voir s'afficher, et les retrouver même après avoir rechargé la page.

## Vérification

Ouvrez le fichier `index.html` dans votre navigateur, ajoutez quelques tâches, rechargez la page, et vérifiez que les tâches sont toujours présentes.

---
