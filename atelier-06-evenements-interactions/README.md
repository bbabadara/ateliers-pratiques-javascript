# Atelier 06 — Événements et interactions

## Objectifs

À la fin de cet atelier, vous serez capable de :

1. Comprendre ce qu'est un événement en JavaScript ;
2. Ajouter des écouteurs d'événements avec `addEventListener` ;
3. Utiliser les événements de clic, de saisie, de soumission de formulaire ;
4. Empêcher le comportement par défaut avec `preventDefault()` ;
5. Utiliser l'objet `event` pour accéder aux informations de l'événement ;
6. Comprendre la propagation d'événements (captage et bouillonnement).

---

## 1. Les événements en JavaScript

Un événement est une action qui se produit dans le navigateur (clic, saisie, chargement de page, etc.). JavaScript peut réagir à ces événements.

---

## 2. Ajouter un écouteur d'événements

```javascript
let bouton = document.getElementById("monBouton");

bouton.addEventListener("click", function() {
    console.log("Le bouton a été cliqué !");
});

// Avec une fonction fléchée
bouton.addEventListener("click", () => {
    console.log("Le bouton a été cliqué !");
});
```

---

## 3. Les événements courants

| Événement | Description |
|-----------|-------------|
| `click` | Clic de souris sur un élément |
| `dblclick` | Double-clic |
| `mouseenter` / `mouseleave` | Souris entre/sort d'un élément |
| `keydown` / `keyup` | Touche pressée/relâchée |
| `input` | Valeur d'un champ modifiée |
| `change` | Valeur d'un select/checkbox modifiée |
| `submit` | Formulaire soumis |
| `load` | Page ou image chargée |
| `scroll` | Défilement de la page |

---

## 4. L'objet event

Le gestionnaire d'événements reçoit un objet `event` en paramètre :

```javascript
bouton.addEventListener("click", function(event) {
    console.log("Type d'événement :", event.type);
    console.log("Cible :", event.target);
    console.log("Position X :", event.clientX);
    console.log("Position Y :", event.clientY);
});
```

---

## 5. Empêcher le comportement par défaut

Pour empêcher le comportement par défaut d'un élément (ex: rechargement de la page lors d'un clic sur un lien ou soumission d'un formulaire) :

```javascript
let formulaire = document.getElementById("monFormulaire");

formulaire.addEventListener("submit", function(event) {
    event.preventDefault(); // Empêche le rechargement de la page
    console.log("Formulaire soumis !");
});
```

---

## 7. Exercices

### Exercice guidé

Voir le dossier `exercice-guide/`. Vous y trouverez un énoncé pas à pas pour gérer des événements en JavaScript.

### Exercice libre

Voir le dossier `exercice-libre/`. Énoncé autonome pour pratiquer les événements.

---
