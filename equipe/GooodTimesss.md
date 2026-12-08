# Fiche individuelle — @GooodTimesss

## Rôle(s)

Plateforme (infra/, compose.yml, stack.yml)

## Ce que j'ai livré

| PR | Titre | Issue fermée |
|---|---|---|
| #1 | chore(team): add GooodTimesss as platform (+ correctif regex pr-hygiene) | #2 |
| #8 | feat(infra): idempotent init-aws.sh | #7 |
| #11 | chore(team): reword CODEOWNERS comment | #10 |
| #15 | docs(docs): interface contract v1 | #14 |
| #18 | feat(infra): networks, volumes, persistence and hardening in compose | #5 |
| #22 | feat(infra): swarm stack with secrets, replicas and rollback | #21 |
| #24 | chore(team): set team name | (en cours) |
| #26 | docs(docs): answer platform questions in RENDU | #25 |

## Les reviews que j'ai faites

| PR relue | Ce que j'ai vérifié / proposé |
|---|---|
| #9 | Ligne Worker dans EQUIPE.md et CODEOWNERS ; conflits à résoudre par rebase signalés |
| #17 | Tests pytest (6 OK), image lancée en --read-only --tmpfs /tmp avec uid 10001, Dockerfile multi-stage + HEALTHCHECK, conformité au contrat (DLQ) |
| #19 | Repéré les @LOGIN_OPS restants dans CODEOWNERS (/docs/, /tests/) et le « Closes # » vide : correctif proposé |

## Une difficulté rencontrée et comment je l'ai résolue

Le check `hygiene` refusait tous les commits, même conformes. En lisant le workflow, j'ai vu que la
regex était collée derrière le hash avec un `^` en double (`^[0-9a-f]+ ^(feat…`) : avec GNU grep,
aucune ligne ne pouvait correspondre. Correctif `${re#^}` (PR #1). Ensuite, le commentaire de la
ligne 3 de CODEOWNERS contenait `@LOGIN_INFRA` et `@LOGIN_OPS` et aurait bloqué le check
« placeholder » à vie pour une équipe de 4 : corrigé dans la PR #11.

## Ce que j'ai appris d'un autre rôle

Côté Worker : un message illisible ne doit pas être supprimé. SQS le redélivre, et après
3 réceptions (le `maxReceiveCount` de ma RedrivePolicy), il part automatiquement en DLQ, sans
bloquer les autres dépôts. J'ai compris le lien direct entre ma configuration d'infra et le code du worker.

## Score `./scripts/check.sh <mon rôle>` en fin d'atelier

```text
━━ Score
  infra    11 / 11
```
