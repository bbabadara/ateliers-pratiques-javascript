# Atelier 05 — DOM et manipulation HTML

## Objectifs

À la fin de cet atelier, vous serez capable de :

1. Comprendre ce qu'est le DOM (Document Object Model) ;
2. Sélectionner des éléments HTML avec `getElementById`, `querySelector`, `querySelectorAll` ;
3. Modifier le contenu et les attributs d'un élément ;
4. Créer et ajouter des éléments dynamiquement ;
5. Supprimer des éléments du DOM ;
6. Modifier les classes CSS d'un élément.

---

## 1. Le DOM (Document Object Model)

Le DOM est une représentation en arbre du document HTML que le navigateur construit. JavaScript peut manipuler ce DOM pour ajouter, modifier ou supprimer des éléments.

---

## 2. Sélectionner des éléments

| Méthode | Rôle | Exemple |
|---------|------|---------|
| `getElementById(id)` | Sélectionne par ID | `document.getElementById("monId")` |
| `querySelector(selector)` | Sélectionne le premier élément correspondant | `document.querySelector(".ma-classe")` |
| `querySelectorAll(selector)` | Sélectionne tous les éléments | `document.querySelectorAll(".ma-classe")` |
| `getElementsByTagName(tag)` | Sélectionne par balise | `document.getElementsByTagName("li")` |
| `getElementsByClassName(classe)` | Sélectionne par classe | `document.getElementsByClassName("ma-classe")` |

```javascript
let titre = document.getElementById("titrePrincipal");
let premierParagraphe = document.querySelector("p");
let tousLesLiens = document.querySelectorAll("a");
```

---

## 3. Modifier le contenu et les attributs

```javascript
let element = document.getElementById("monElement");

// Modifier le texte
element.textContent = "Nouveau texte";
element.innerHTML = "<strong>Texte en gras</strong>";

// Modifier un attribut
element.setAttribute("id", "nouvelId");
element.getAttribute("id");

// Modifier une classe CSS
element.classList.add("nouvelle-classe");
element.classList.remove("ancienne-classe");
element.classList.toggle("active");
element.classList.contains("active");
```

---

## 4. Créer et ajouter des éléments

```javascript
// Créer un nouvel élément
let nouveauParagraphe = document.createElement("p");
nouveauParagraphe.textContent = "Ceci est un nouveau paragraphe";

// L'ajouter au DOM
document.body.appendChild(nouveauParagraphe);

// Ou l'ajouter à un élément spécifique
let container = document.getElementById("conteneur");
container.appendChild(nouveauParagraphe);
```

---

## 5. Supprimer des éléments

```javascript
let element = document.getElementById("monElement");
element.remove();

// Ou depuis le parent
let parent = document.getElementById("parent");
parent.removeChild(element);
```

---

## 7. Exercices

### Exercice guidé

Voir le dossier `exercice-guide/`. Vous y trouverez un énoncé pas à pas pour manipuler le DOM en JavaScript.

### Exercice libre

Voir le dossier `exercice-libre/`. Énoncé autonome pour pratiquer la manipulation du DOM.

---
