# Exercice guidé — Compteur avec boutons

## Énoncé

Créez un compteur avec des boutons "Moins", "Réinitialiser" et "Plus" qui met à jour l'affichage en temps réel.

## Ce que vous devez faire

1. Créez un fichier `index.html` avec :
   - Un élément affichant le nombre actuel (ex: `<span id="compteur">0</span>`)
   - Trois boutons : "Moins", "Réinitialiser", "Plus"
2. Écrivez du JavaScript qui :
   - Gère le clic sur chaque bouton
   - Met à jour le nombre affiché
   - Empêche le nombre de descendre en dessous de 0

## Squelette à compléter

```html
<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <title>Compteur</title>
</head>
<body>
    <h1>Compteur</h1>
    
    <div>
        <button id="btnMoins">-</button>
        <span id="compteur">0</span>
        <button id="btnPlus">+</button>
    </div>
    
    <button id="btnReset">Réinitialiser</button>
    
    <script>
        // TODO 1 : Sélectionner les éléments du DOM (compteur et boutons)
        
        // TODO 2 : Déclarer une variable compteur avec la valeur 0
        
        // TODO 3 : Fonction pour mettre à jour l'affichage
        
        // TODO 4 : Ajouter un écouteur sur le bouton "Plus"
        
        // TODO 5 : Ajouter un écouteur sur le bouton "Moins" (ne pas descendre en dessous de 0)
        
        // TODO 6 : Ajouter un écouteur sur le bouton "Réinitialiser"
    </script>
</body>
</html>
```

## Résultat attendu

L'utilisateur peut cliquer sur "Plus" pour augmenter, "Moins" pour diminuer (minimum 0), et "Réinitialiser" pour remettre à 0.

## Vérification

Ouvrez le fichier `index.html` dans votre navigateur et testez les boutons.

---
