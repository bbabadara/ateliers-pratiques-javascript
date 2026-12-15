# Atelier 16 — API REST complète

## Objectifs

À la fin de cet atelier, vous serez capable de :

1. Créer une API REST complète avec Express ;
2. Implémenter toutes les opérations CRUD (Create, Read, Update, Delete) ;
3. Valider les données d'entrée ;
4. Retourner des codes HTTP appropriés ;
5. Protéger certaines routes avec une authentification ;
6. Construire une API complète et cohérente.

---

## 1. Architecture d'une API REST

Une API REST suit les principes suivants :
- Chaque ressource a une URL unique (ex: `/livres`, `/livres/1`).
- Les verbes HTTP définissent l'action (GET, POST, PUT, DELETE).
- Les réponses utilisent des codes HTTP appropriés.
- Les données sont échangées au format JSON.

---

## 2. Structure d'une API REST complète

| Méthode | URL | Rôle | Code HTTP |
|---------|-----|------|-----------|
| GET | `/livres` | Liste tous les livres | 200 |
| GET | `/livres/:id` | Récupère un livre par ID | 200, 404 |
| POST | `/livres` | Crée un livre | 201 |
| PUT | `/livres/:id` | Met à jour un livre | 200, 404 |
| DELETE | `/livres/:id` | Supprime un livre | 204, 404 |

---

## 7. Exercices

### Exercice guidé

Voir le dossier `exercice-guide/`. Vous y trouverez un énoncé pas à pas pour créer une API REST complète.

### Exercice libre

Voir le dossier `exercice-libre/`. Énoncé autonome pour pratiquer la création d'une API REST complète.

---
