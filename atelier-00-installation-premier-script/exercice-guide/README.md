# Exercice guidé — Premier script JavaScript

## Énoncé

Écrivez un programme JavaScript qui affiche des informations personnelles.

## Ce que vous devez faire

1. Créez un fichier `index.html` avec une balise `<script>` à l'intérieur.
2. Déclarez les variables suivantes :
   - `prenom` (chaîne de caractères)
   - `nom` (chaîne de caractères)
   - `age` (nombre entier)
   - `estEtudiant` (booléen)
3. Affichez ces informations dans la console du navigateur avec `console.log()`.
4. Affichez également un message d'accueil avec `alert()`.
5. Utilisez une template literal (f-string JavaScript) pour afficher une phrase complète.

## Squelette à compléter

```html
<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <title>Mon premier script JavaScript</title>
</head>
<body>
    <h1>Mon premier script JavaScript</h1>
    <script>
        // TODO 1 : Déclarer les variables prenom, nom, age, estEtudiant
        
        // TODO 2 : Afficher les informations avec console.log()
        
        // TODO 3 : Afficher un message d'accueil avec alert()
        
        // TODO 4 : Utiliser une template literal pour afficher une phrase complète
        // Exemple : "Bonjour Jean Dupont, vous avez 25 ans."
    </script>
</body>
</html>
```

## Résultat attendu

Dans la console du navigateur (F12 → Console) :
```
Bonjour Jean Dupont, vous avez 25 ans.
Âge : 25
Étudiant : true
```

Une fenêtre d'alerte apparaît également avec : `Bonjour Jean Dupont !`

## Vérification

Ouvrez le fichier `index.html` dans votre navigateur, puis ouvrez la console des développeurs (F12 → onglet Console) pour voir les messages.

---
