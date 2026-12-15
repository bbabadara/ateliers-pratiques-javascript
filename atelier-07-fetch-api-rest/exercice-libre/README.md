# Exercice libre — Galerie d'images depuis une API

## Énoncé

Concevez, sans squelette fourni, une galerie d'images qui charge des images depuis une API publique.

## Fonctionnalités attendues

1. Un conteneur HTML pour afficher les images.
2. Utilisez l'API `https://jsonplaceholder.typicode.com/photos` pour récupérer des images.
3. Affichez les 10 premières images avec leur titre.
4. Chaque image doit être affichée dans une `<div>` avec une `<img>` et un `<p>` pour le titre.
5. Gérer les erreurs avec `try/catch`.

## Contraintes

- Aucun squelette n'est fourni : créez le fichier HTML et JavaScript vous-même.
- Utilisez `fetch()` et `async/await`.
- Chaque image doit avoir une largeur limitée (ex: `style="max-width: 200px"`).

## Exemple de rendu

```
[Image 1]   [Image 2]   [Image 3]   ...
Titre 1     Titre 2     Titre 3     ...
```

## Livrable attendu

Un fichier HTML avec du JavaScript qui affiche une galerie d'images depuis l'API.

Bonne chance !
