# Exercice guidé — Objets et JSON en JavaScript

## Énoncé

Écrivez un programme JavaScript qui manipule des objets et du format JSON.

## Ce que vous devez faire

1. Déclarez un objet `utilisateur` avec les propriétés : `nom`, `prenom`, `email`, `age`.
2. Affichez les propriétés avec la notation pointée et la notation crochets.
3. Ajoutez une propriété `ville` à l'objet.
4. Supprimez la propriété `age`.
5. Convertissez l'objet en chaîne JSON avec `JSON.stringify()`.
6. Recréez un objet à partir d'une chaîne JSON avec `JSON.parse()`.
7. Utilisez `Object.keys()` pour afficher toutes les clés de l'objet.

## Squelette à compléter

```javascript
// TODO 1 : Déclarer un objet utilisateur avec nom, prenom, email, age

// TODO 2 : Afficher les propriétés avec la notation pointée et crochets

// TODO 3 : Ajouter une propriete ville à l'objet

// TODO 4 : Supprimer la propriete age

// TODO 5 : Convertir l'objet en chaîne JSON avec JSON.stringify()

// TODO 6 : Recréer un objet à partir d'une chaîne JSON avec JSON.parse()

// TODO 7 : Utiliser Object.keys() pour afficher toutes les clés
```

## Résultat attendu

```
Nom : Dupont
Email : jean.dupont@example.com
Ville : Lyon
Clés : nom, prenom, email, ville
Objet JSON : {"nom":"Dupont","prenom":"Jean","email":"jean.dupont@example.com","ville":"Lyon"}
```

## Vérification

Ouvrez le fichier JavaScript dans votre navigateur (ou exécutez avec `node`) et ouvrez la console pour voir les résultats.

---
