# Exercice libre — Système d'authentification complet

## Énoncé

Concevez, sans squelette fourni, un système d'authentification complet avec Express.

## Fonctionnalités attendues

1. Inscription avec hachage du mot de passe.
2. Connexion avec création de session.
3. Déconnexion.
4. Route protégée accessible uniquement aux utilisateurs connectés.
5. Gestion des erreurs (mauvais email, mauvais mot de passe, utilisateur déjà existant).

## Contraintes

- Aucun squelette n'est fourni.
- Utilisez Express, express-session et bcrypt.
- Retournez des codes HTTP appropriés (200, 201, 400, 401, 409).
- Stockez les utilisateurs en mémoire (tableau ou objet).

## Livrable attendu

Un fichier `serveur.js` qui implémente un système d'authentification complet.

Bonne chance !
