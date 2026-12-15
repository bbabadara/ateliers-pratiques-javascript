# Exercice guidé — SPA Bibliothèque

## Énoncé

Créez une application à page unique (SPA) pour une bibliothèque avec trois pages : Accueil, Livres et Contact.

## Ce que vous devez faire

1. Créez un fichier `index.html` avec :
   - Un menu de navigation avec des liens vers les différentes pages (`#accueil`, `#livres`, `#contact`)
   - Un conteneur `<div id="contenu"></div>` pour afficher le contenu dynamique
2. Écrivez du JavaScript qui :
   - Gère le changement de hash dans l'URL
   - Affiche le contenu approprié dans le conteneur selon le hash
   - Charge la vue appropriée au chargement de la page

## Squelette à compléter

```html
<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <title>Bibliothèque SPA</title>
</head>
<body>
    <nav>
        <a href="#accueil">Accueil</a>
        <a href="#livres">Livres</a>
        <a href="#contact">Contact</a>
    </nav>
    
    <div id="contenu"></div>
    
    <script>
        // TODO 1 : Sélectionner l'élément #contenu
        
        // TODO 2 : Créer une fonction router() qui affiche le contenu selon le hash
        
        // TODO 3 : Ajouter un écouteur sur l'événement hashchange
        
        // TODO 4 : Appeler router() au chargement de la page
    </script>
</body>
</html>
```

## Résultat attendu

L'utilisateur peut cliquer sur les liens du menu et voir le contenu changer sans rechargement de page.

## Vérification

Ouvrez le fichier `index.html` dans votre navigateur et cliquez sur les différents liens du menu.

---
