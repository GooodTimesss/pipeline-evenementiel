# Fiche individuelle — @Ahlclark07

## Rôle(s)

API (`api/`)

## Ce que j'ai livré

| PR | Titre | Issue fermée |
|---|---|---|
| #12 | chore(team): add Ahlclark07 as api | #6 |
| #16 | feat(api): routes HTTP, métriques Prometheus et Dockerfile multi-stage | #13 |
| #41 | fix(api): set WORKDIR in builder stage (DL3045) | #31 |
| (en cours) | docs(api): rédiger la section API dans RENDU.md et mettre à jour la fiche | #42 |

## Les reviews que j'ai faites

| PR relue | Ce que j'ai vérifié / proposé |
|---|---|
| #15 | Vérifié toute la partie API de `docs/CONTRAT.md` par rapport à `api/app.py` et `api/tests/test_app.py` ; signalé l'oubli de `submitted_at` dans le tableau DynamoDB et du champ `version` dans la réponse de `GET /healthz`, puis validé après correction. |

## Une difficulté rencontrée et comment je l'ai résolue

Lors de l'écriture du `Dockerfile` multi-stage de l'API, j'avais laissé `COPY requirements.txt .` dans le stage `builder` sans définir de `WORKDIR` au préalable. Le build Docker fonctionnait en local, mais `hadolint` en CI a levé la règle `DL3045` (`COPY to a relative destination without WORKDIR set`), bloquant le job `lint` sur `main`. J'ai corrigé le problème en ajoutant `WORKDIR /build` dans le stage `builder` (PR #41).

## Ce que j'ai appris d'un autre rôle

Côté Plateforme et Contrat d'interface : l'importance d'aligner strictement les noms de ressources AWS (`uploads`, `jobs`, `results`), les champs JSON des messages SQS (`job_id`, `bucket`, `key`, `submitted_at`) et le mécanisme de lecture des Docker secrets (`/run/secrets/`) avant d'intégrer les services entre eux.

## Score `./scripts/check.sh api` en fin d'atelier

```text
(à coller après le test complet sur la stack compose)
```
