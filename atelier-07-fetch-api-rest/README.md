# Atelier 07 — Requêtes HTTP et fetch

## Objectifs

À la fin de cet atelier, vous serez capable de :

1. Comprendre le principe des requêtes HTTP asynchrones ;
2. Utiliser l'API `fetch()` pour récupérer des données ;
3. Traiter les réponses JSON avec `.json()` ;
4. Gérer les erreurs avec `.catch()` ou `try/catch` ;
5. Comprendre les codes HTTP (200, 201, 404, 500) ;
6. Envoyer des données avec `POST` et `POST` avec `JSON`.

---

## 1. L'API Fetch

L'API `fetch` permet de faire des requêtes HTTP depuis le navigateur de manière asynchrone.

```javascript
fetch('https://api.exemple.com/donnees')
    .then(response => response.json())
    .then(donnees => console.log(donnees))
    .catch(erreur => console.error('Erreur :', erreur));
```

Avec `async/await` :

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

## 2. Les codes HTTP principaux

| Code | Signification | Utilisation |
|------|-------------|-------------|
| 200 | OK | Requête réussie |
| 201 | Created | Ressource créée avec succès |
| 204 | No Content | Succès sans contenu |
| 400 | Bad Request | Requête invalide |
| 401 | Unauthorized | Non authentifié |
| 404 | Not Found | Ressource introuvable |
| 500 | Internal Server Error | Erreur serveur |

---

## 3. Envoyer des données (POST)

```javascript
let donnees = {
    titre: "Mon article",
    auteur: "Jean Dupont"
};

fetch('https://api.exemple.com/articles', {
    method: 'POST',
    headers: {
        'Content-Type': 'application/json'
    },
    body: JSON.stringify(donnees)
})
    .then(reponse => reponse.json())
    .then(resultat => console.log(resultat))
    .catch(erreur => console.error(erreur));
```

---

## 4. Exemple complet : chargement d'articles

```javascript
async function chargerArticles() {
    try {
        let reponse = await fetch('https://jsonplaceholder.typicode.com/posts');
        
        if (!reponse.ok) {
            throw new Error('Erreur HTTP : ' + reponse.status);
        }
        
        let articles = await reponse.json();
        
        let container = document.getElementById('listeArticles');
        articles.slice(0, 5).forEach(article => {
            let element = document.createElement('div');
            element.textContent = article.titre;
            container.appendChild(element);
        });
        
    } catch (erreur) {
        console.error('Erreur lors du chargement :', erreur);
    }
}

chargerArticles();
```

---

## 7. Exercices

### Exercice guidé

Voir le dossier `exercice-guide/`. Vous y trouverez un énoncé pas à pas pour utiliser l'API Fetch en JavaScript.

### Exercice libre

Voir le dossier `exercice-libre/`. Énoncé autonome pour pratiquer les requêtes HTTP.

---
