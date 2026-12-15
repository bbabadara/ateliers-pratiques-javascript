# Atelier 12 — API REST côté client

## Objectifs

À la fin de cet atelier, vous serez capable de :

1. Consommer une API REST depuis le frontend avec `fetch()` ;
2. Afficher les données reçues dans le DOM ;
3. Gérer les erreurs de requête ;
4. Créer un formulaire qui envoie des données à une API avec `POST` ;
5. Comprendre le cycle de vie d'une requête HTTP côté client.

---

## 1. Consommer une API avec fetch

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
            element.innerHTML = `<h3>${article.titre}</h3><p>${article.corps}</p>`;
            container.appendChild(element);
        });
        
    } catch (erreur) {
        console.error('Erreur lors du chargement :', erreur);
    }
}

chargerArticles();
```

---

## 2. Envoyer des données avec POST

```javascript
async function creerArticle(titre, auteur) {
    try {
        let reponse = await fetch('https://jsonplaceholder.typicode.com/posts', {
            method: 'POST',
            headers: {
                'Content-Type': 'application/json'
            },
            body: JSON.stringify({
                titre: titre,
                auteur: auteur
            })
        });
        
        if (!reponse.ok) {
            throw new Error('Erreur HTTP : ' + reponse.status);
        }
        
        let resultat = await reponse.json();
        console.log('Article créé :', resultat);
        
    } catch (erreur) {
        console.error('Erreur lors de la création :', erreur);
    }
}
```

---

## 7. Exercices

### Exercice guidé

Voir le dossier `exercice-guide/`. Vous y trouverez un énoncé pas à pas pour consommer une API REST depuis le frontend.

### Exercice libre

Voir le dossier `exercice-libre/`. Énoncé autonome pour pratiquer la consommation d'API REST.

---
