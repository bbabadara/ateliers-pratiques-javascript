# Exercice libre — Galerie d'images avec chargement asynchrone

## Énoncé

Concevez, sans squelette fourni, une galerie d'images qui charge des images depuis une API avec `async/await`.

## Fonctionnalités attendues

1. Un bouton "Charger les images" dans le HTML.
2. Un conteneur pour afficher les images.
3. Lorsque l'utilisateur clique sur le bouton :
   - Récupérez 5 images depuis `https://jsonplaceholder.typicode.com/photos`
   - Affichez chaque image avec son titre dans le conteneur
   - Affichez un message de chargement pendant l'attente
   - Gérez les erreurs avec `try/catch`

## Contraintes

- Aucun squelette n'est fourni.
- Utilisez `async/await` et `fetch()`.
- Affichez un indicateur de chargement (ex: "Chargement en cours...") pendant que les images se chargent.
- Chaque image doit avoir une largeur limitée (ex: `style="max-width: 200px"`).

## Exemple de rendu

```
Chargement en cours...

[Image 1]   [Image 2]   [Image 3]   ...
Titre 1     Titre 2     Titre 3     ...
```

## Livrable attendu

Un fichier HTML avec du JavaScript qui charge et affiche des images de manière asynchrone.

Bonne chance !
