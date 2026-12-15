# Atelier 18 — Tests unitaires

## Objectifs

À la fin de cet atelier, vous serez capable de :

1. Comprendre ce qu'est un test unitaire ;
2. Installer et configurer Jest (ou Vitest) ;
3. Écrire des tests pour des fonctions simples ;
4. Tester des composants React ;
5. Utiliser les assertions courantes (toBe, toEqual, toBeNull, etc.) ;
6. Intégrer les tests dans le workflow de développement.

---

## 1. Qu'est-ce qu'un test unitaire ?

Un test unitaire vérifie qu'une unité de code (généralement une fonction) fonctionne correctement de manière isolée.

---

## 2. Installation de Jest

```bash
npm install --save-dev jest
```

Ajoutez le script de test dans `package.json` :

```json
{
    "scripts": {
        "test": "jest"
    }
}
```

---

## 3. Écrire un premier test

```javascript
// fonctions.js
function additionner(a, b) {
    return a + b;
}

module.exports = { additionner };
```

```javascript
// fonctions.test.js
const { additionner } = require('./fonctions');

test('additionner additionne deux nombres', () => {
    expect(additionner(2, 3)).toBe(5);
    expect(additionner(-1, 1)).toBe(0);
    expect(additionner(0, 0)).toBe(0);
});
```

Lancez les tests avec :

```bash
npm test
```

---

## 4. Assertions courantes

| Méthode | Rôle | Exemple |
|---------|------|---------|
| `toBe(valeur)` | Égalité stricte | `expect(1 + 1).toBe(2)` |
| `toEqual(valeur)` | Égalité profonde | `expect({a: 1}).toEqual({a: 1})` |
| `toBeNull()` | Valeur nulle | `expect(null).toBeNull()` |
| `toBeTruthy()` | Valeur vraie | `expect(1).toBeTruthy()` |
| `toBeFalsy()` | Valeur fausse | `expect(0).toBeFalsy()` |
| `toThrow()` | Lance une erreur | `expect(() => { throw new Error('erreur') }).toThrow()` |

---

## 7. Exercices

### Exercice guidé

Voir le dossier `exercice-guide/`. Vous y trouverez un énoncé pas à pas pour écrire des tests unitaires.

### Exercice libre

Voir le dossier `exercice-libre/`. Énoncé autonome pour pratiquer les tests unitaires.

---
