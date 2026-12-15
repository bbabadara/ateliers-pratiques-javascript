# Atelier 11 — Single Page Application (SPA)

## Objectifs

À la fin de cet atelier, vous serez capable de :

1. Comprendre le concept de Single Page Application (SPA) ;
2. Créer un routeur maison basé sur le hash de l'URL (`#`) ;
3. Afficher différentes vues sans recharger la page ;
4. Gérer la navigation entre les vues ;
5. Maintenir l'état de l'application entre les changements de vue.

---

## 1. Qu'est-ce qu'une SPA ?

Une Single Page Application (SPA) est une application web qui charge une seule page HTML et met à jour le contenu dynamiquement sans recharger toute la page.

## 2. Le routeur maison basé sur le hash

```javascript
// Fonction de routage
function router() {
    let hash = window.location.hash || '#/accueil';
    
    let contenu = document.getElementById('contenu');
    
    switch (hash) {
        case '#/accueil':
            contenu.innerHTML = '<h2>Accueil</h2><p>Bienvenue sur notre site !</p>';
            break;
        case '#/a-propos':
            contenu.innerHTML = '<h2>À propos</h2><p>Nous sommes une entreprise passionnée.</p>';
            break;
        case '#/contact':
            contenu.innerHTML = '<h2>Contact</h2><p>Email : contact@example.com</p>';
            break;
        default:
            contenu.innerHTML = '<h2>404 - Page non trouvée</h2>';
    }
}

// Écouter les changements de hash
window.addEventListener('hashchange', router);

// Charger la vue initiale
window.addEventListener('load', router);
```

---

## 7. Exercices

### Exercice guidé

Voir le dossier `exercice-guide/`. Vous y trouverez un énoncé pas à pas pour créer une SPA avec un routeur maison.

### Exercice libre

Voir le dossier `exercice-libre/`. Énoncé autonome pour pratiquer la création d'une SPA.

---
