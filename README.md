# ProfesseurMahe — app Mistral

Application déployée sur la **plateforme Mistral Apps**, décrite par
`mistral.json` (schemaVersion 2). Plus aucun hébergement Raspberry Pi :
le build, le déploiement et l'exécution passent entièrement par le CLI
`mistral` et les images construites depuis `deploy/docker/`.

## Modules déployés (mistral.json)

| Module | Type | Route | Runtime | Rôle |
| --- | --- | --- | --- | --- |
| `api` | app | `/api` | python (FastAPI, `apps/api`) | backend HTTP |
| `web` | app | `/` | node (TanStack Start, `apps/web`) | frontend statique/servur |
| `postgres` | managed | — | postgres géré par la plateforme | base de données |

## Build

Le build est déclenché par la plateforme à partir des Dockerfiles
déclarés dans `mistral.json` :

- `deploy/docker/Dockerfile.api` — cible `api` (image runtime python, non-root, healthcheck `/api/health/live`)
- `deploy/docker/Dockerfile.web` — cible `runtime` (image node servant `.output/server/index.mjs`)

En local, pour vérifier la résolution des modules :

```bash
mistral apps modules
```

## Développement

```bash
mistral apps install   # installe les dépendances (uv lock + bun install)
mistral apps dev       # stack de dev locale (api + web + postgres)
```

## Déploiement

```bash
mistral apps deploy    # build + déploiement des 3 modules depuis mistral.json
mistral apps list      # apps déployées
mistral apps logs      # journaux (build/runtime, par module ou gateway)
```

Connexion requise : `mistral login` (organisation `mahe.quemener`,
workspace par défaut). La clé `MISTRAL_API_KEY` du `.env` local sert aux
appels API en développement.

## Les 3 agents IA

Trois agents autonomes (SDK Agents, `mistral agents deploy`) :

| Agent | Dossier | Rôle |
| --- | --- | --- |
| `tuteur-mahe` | `agents/tuteur-mahe` | accompagnement pédagogique des élèves |
| `correcteur-mahe` | `agents/correcteur-mahe` | préparation des corrections et feedbacks |
| `assistant-mahe` | `agents/assistant-mahe` | gestion administrative (messages, calendrier, cours) |

```bash
mistral agents deploy agents/tuteur-mahe
mistral agents deploy agents/correcteur-mahe
mistral agents deploy agents/assistant-mahe
mistral agents list    # agents déployés dans le workspace
```

Chaque agent est un projet Python autonome (`main.py` + `mistral.json`
kind `agent` + `Dockerfile`), déployé en une commande.

## Arborescence

```
mistral.json            ← config de déploiement (3 modules)
apps/api/               ← backend FastAPI
apps/web/               ← frontend TanStack Start
packages/               ← packages partagés (py + ts)
deploy/docker/          ← Dockerfile.api, Dockerfile.web, init postgres
tools/                  ← scripts d'installation (uv, bun, lockfiles)
agents/                 ← les 3 agents IA déployables
```
