# Atelier 08 — Promesses et async/await

## Objectifs

À la fin de cet atelier, vous serez capable de :

1. Comprendre ce qu'est une Promise en JavaScript ;
2. Créer une promesse avec `new Promise()` ;
3. Utiliser `.then()`, `.catch()` et `.finally()` ;
4. Utiliser `async/await` pour écrire du code asynchrone de manière synchrone ;
5. Gérer les erreurs avec `try/catch` ;
6. Exécuter plusieurs promesses en parallèle avec `Promise.all()`.

---

## 1. Les Promesses

Une Promise représente une valeur qui sera disponible dans le futur (ou une erreur).

```javascript
let maPromise = new Promise((resolve, reject) => {
    let succes = true;
    if (succes) {
        resolve("Succès !");
    } else {
        reject("Erreur !");
    }
});

maPromise
    .then(resultat => console.log(resultat))
    .catch(erreur => console.error(erreur));
```

---

## 2. async/await

`async` et `await` permettent d'écrire du code asynchrone de manière plus linéaire :

```javascript
async function chargerDonnees() {
    try {
        let reponse = await fetch('https://api.exemple.com/donnees');
        let donnees = await reponse.json();
        console.log(donnees);
    } catch (erreur) {
        console.error('Erreur :', erreur);
    }
}
```

---

## 3. Promise.all()

`Promise.all()` permet d'exécuter plusieurs promesses en parallèle :

```javascript
let promesse1 = fetch('https://api.exemple.com/donnees1');
let promesse2 = fetch('https://api.exemple.com/donnees2');

Promise.all([promesse1, promesse2])
    .then(resultats => {
        // resultats est un tableau avec les réponses des deux promesses
    })
    .catch(erreur => {
        console.error(erreur);
    });
```

---

## 7. Exercices

### Exercice guidé

Voir le dossier `exercice-guide/`. Vous y trouverez un énoncé pas à pas pour manipuler les promesses et async/await en JavaScript.

### Exercice libre

Voir le dossier `exercice-libre/`. Énoncé autonome pour pratiquer les promesses.

---
