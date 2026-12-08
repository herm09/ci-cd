# ci-cd – Projet d'entraînement CI/CD (Vite, Vitest, oxlint, Docker)

Projet support d'un cours sur l'intégration et le déploiement continus. L'application elle-même est volontairement minimale (le template **Vite + TypeScript** avec un compteur, plus une fonction `sum`) : l'intérêt est dans l'outillage autour.

## Ce que contient le projet

- **Application** : `src/main.ts` affiche la page et le compteur (`src/counter.ts`).
- **Tests** : `test/sum.test.ts` teste la fonction `sum` avec **Vitest**, en suivant la structure *Given / When / Then*.
- **Lint** : **oxlint** est configuré dans `.oxlintrc.json` (interdiction de `console`, de `any` en TypeScript et des tests désactivés).
- **Docker** :
  - `Dockerfile` : build **multi-stage** : une image Node 24 construit l'application (`npm run build`), puis seuls les fichiers de `dist/` sont copiés dans une image **nginx** qui les sert sur le port 80. L'image finale est légère et ne contient ni Node ni le code source.
  - `Dockerfile.bad` : contre-exemple gardé pour comparer (une seule étape, image plus lourde, `npm run build` lancé avant la copie du code source).

## Technologies

- TypeScript
- Vite (variante `rolldown-vite`)
- Vitest
- oxlint
- Docker et nginx

## Installation

Il faut [Node.js](https://nodejs.org/) 20 ou plus récent (le Dockerfile utilise Node 24).

```bash
git clone https://github.com/herm09/ci-cd.git
cd ci-cd
npm install
```

## Commandes

| Commande | Rôle |
|---|---|
| `npm run dev` | Serveur de développement (http://localhost:5173) |
| `npm run build` | Vérification TypeScript puis build dans `dist/` |
| `npm run preview` | Prévisualisation du build |
| `npm test` | Lancement des tests Vitest |
| `npm run lint` | Analyse du code avec oxlint |

## Lancer avec Docker

```bash
docker build -t ci-cd .
docker run --rm -p 8080:80 ci-cd
```

Puis ouvrir http://localhost:8080.
