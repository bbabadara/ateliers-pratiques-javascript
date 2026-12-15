# Exercice libre — Formulaire de contact avec validation

## Énoncé

Concevez, sans squelette fourni, un formulaire de contact avec validation en temps réel.

## Fonctionnalités attendues

1. Un formulaire avec les champs : nom, email, message.
2. Un bouton "Envoyer".
3. Validation en temps réel : afficher un message d'erreur si un champ est vide ou si l'email est invalide.
4. Empêcher l'envoi du formulaire si les données sont invalides (`preventDefault()`).
5. Afficher un message de succès si le formulaire est valide.

## Contraintes

- Aucun squelette n'est fourni.
- Utilisez `addEventListener` pour gérer le submit du formulaire.
- Utilisez `event.preventDefault()` pour empêcher l'envoi réel.
- Utilisez une expression régulière pour valider l'email.
- Affichez les messages d'erreur dans des éléments `<span>` ou `<div>` dédiés.

## Exemple de comportement

```
Nom : [champ vide] → "Ce champ est requis"
Email : "pas-un-email" → "Email invalide"
Message : "Bonjour" → OK
Cliquer sur Envoyer → "Message envoyé avec succès !"
```

## Livrable attendu

Un fichier HTML avec du JavaScript qui valide un formulaire en temps réel.

Bonne chance !
