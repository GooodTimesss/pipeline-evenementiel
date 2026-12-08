# 📜 Contrat d'interface — v1

> Source de vérité partagée par l'API, le worker, la plateforme et la CI.
> Valeurs alignées sur les tests du template (api/tests, worker/tests, tests/e2e.sh).
> Toute modification passe par une PR relue par les rôles concernés.
>
> Validé par : API ☐ · Worker ☐ · Plateforme ☑ · CI & Ops ☐
> Validé par : API ☐ · Worker ☐ · Plateforme ☐ · CI & Ops ☑

## Ressources AWS (Floci)

| Élément | Valeur |
|---|---|
| Endpoint (dans le réseau Docker) | `http://floci:4566` |
| Région | `us-east-1` |
| Bucket S3 | `uploads` |
| Queue SQS | `jobs` |
| Dead-letter queue | `jobs-dlq`, `maxReceiveCount=3` |
| Table DynamoDB | `results`, clé de partition `job_id` (S), PAY_PER_REQUEST |
| Clé S3 d'un fichier | `<job_id>/<nom_du_fichier>` |

## Message SQS (JSON, publié par l'API)

```json
{
  "job_id": "uuid4 (36 caractères)",
  "bucket": "uploads",
  "key": "<job_id>/<nom_du_fichier>",
  "submitted_at": "date ISO 8601 (UTC)"
}
```

## Item DynamoDB (`results`)

| Attribut | Type | Écrit par | Remarque |
|---|---|---|---|
| `job_id` | S | API | clé de partition |
| `status` | S | API puis Worker | `PENDING` → `DONE` ou `FAILED` |
| `filename` | S | API | nom d'origine du fichier |
| `submitted_at` | S | API | date ISO 8601 (UTC) du dépôt |
| `lines`, `words`, `bytes` | N | Worker | si `DONE` |
| `sha256` | S | Worker | empreinte hexadécimale, si `DONE` |
| `error` | S | Worker | si `FAILED` (ex. « fichier introuvable ») |
| `processed_at` | S | Worker | date ISO 8601 (UTC) du traitement |

## API HTTP (port 8000)

| Route | Requête | Réponses |
|---|---|---|
| `POST /upload` | multipart, champ `file` | 202 `{"job_id": …}` · 400 si aucun fichier |
| `GET /status/<job_id>` | — | 200 l'item DynamoDB · 404 si inconnu |
| `GET /healthz` | — | 200 `{"status": "ok", "version": "<APP_VERSION>"}` · 503 si Floci injoignable |
| `GET /metrics` | — | 200, format Prometheus |

## Gestion des erreurs du worker

| Cas | Décision |
|---|---|
| Succès | item `DONE` avec statistiques, puis `delete_message` |
| Fichier S3 absent | item `FAILED` avec `error`, puis `delete_message` |
| Message illisible | pas de `delete_message` : re-livré, puis DLQ après 3 réceptions |

## Métriques Prometheus

| Service | Port | Métriques |
|---|---|---|
| API | 8000 (`/metrics`) | `uploads_total`, `http_requests_total{route,code}`, `upload_bytes` (histogramme) |
| Worker | 9100 (`/metrics`) | `jobs_processed_total`, `jobs_failed_total`, `job_processing_seconds` |

## Configuration commune

| Variable | Défaut |
|---|---|
| `AWS_ENDPOINT_URL` | `http://floci:4566` |
| `AWS_DEFAULT_REGION` | `us-east-1` |
| `BUCKET_NAME` | `uploads` |
| `QUEUE_NAME` | `jobs` |
| `TABLE_NAME` | `results` |

**Secrets** : `aws_access_key_id` et `aws_secret_access_key`, lus dans `/run/secrets/<nom>`
(Docker secrets, mode Swarm). S'ils sont absents (mode compose), lecture des variables
`AWS_ACCESS_KEY_ID` / `AWS_SECRET_ACCESS_KEY` (identifiants factices de Floci).
