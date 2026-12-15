# Exercice libre — Formulaire de contact avec envoi vers une API

## Énoncé

Concevez, sans squelette fourni, un formulaire de contact qui envoie les données vers une API REST.

## Fonctionnalités attendues

1. Un formulaire HTML avec les champs : nom, email, message.
2. Un bouton "Envoyer".
3. Lorsque l'utilisateur soumet le formulaire :
   - Récupérez les valeurs des champs.
   - Envoyez-les vers une API avec `fetch()` et `method: 'POST'`.
   - Affichez un message de succès ou d'erreur selon la réponse.
4. Empêche le rechargement de la page (`event.preventDefault()`).

## Contraintes

- Aucun squelette n'est fourni.
- Utilisez `async/await` et `fetch()`.
- Utilisez `JSON.stringify()` pour envoyer les données.
- Affichez un message de chargement pendant l'envoi.

## Exemple de rendu

```
Nom : [champ de texte]
Email : [champ de texte]
Message : [zone de texte]
[Bouton Envoyer]

→ Après envoi : "Message envoyé avec succès !" ou "Erreur lors de l'envoi."
```

## Livrable attendu

Un fichier HTML avec du JavaScript qui envoie un formulaire vers une API REST.

Bonne chance !
