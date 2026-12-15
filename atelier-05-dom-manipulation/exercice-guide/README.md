# Exercice guidé — Liste de tâches (Todo List) simple

## Énoncé

Créez une page web qui permet d'ajouter des éléments à une liste via un formulaire.

## Ce que vous devez faire

1. Créez un fichier `index.html` avec :
   - Un champ de saisie (`<input>`) avec un ID
   - Un bouton "Ajouter"
   - Une liste vide (`<ul>`) avec un ID
2. Écrivez du JavaScript qui :
   - Récupère la valeur du champ de saisie
   - Crée un nouvel élément `<li>` avec cette valeur
   - L'ajoute à la liste `<ul>`
   - Vide le champ de saisie après l'ajout

## Squelette à compléter

```html
<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <title>Liste de tâches</title>
</head>
<body>
    <h1>Ma liste de tâches</h1>
    
    <input type="text" id="nouvelleTache" placeholder="Entrez une tâche...">
    <button id="boutonAjouter">Ajouter</button>
    
    <ul id="listeTaches">
        <!-- Les tâches seront ajoutées ici -->
    </ul>

    <script>
        // TODO 1 : Sélectionner les éléments du DOM (input, bouton, liste)
        
        // TODO 2 : Ajouter un écouteur d'événement sur le bouton
        
        // TODO 3 : Dans l'écouteur, récupérer la valeur de l'input
        
        // TODO 4 : Créer un nouvel élément <li> avec cette valeur
        
        // TODO 5 : L'ajouter à la liste <ul>
        
        // TODO 6 : Vider le champ de saisie
    </script>
</body>
</html>
```

## Résultat attendu

L'utilisateur peut taper du texte dans le champ, cliquer sur "Ajouter", et voir le texte apparaître dans la liste.

## Vérification

Ouvrez le fichier `index.html` dans votre navigateur et testez l'ajout de tâches.

---
