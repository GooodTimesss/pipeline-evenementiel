# 📝 Rendu de l'équipe

> Chaque section est rédigée par le(s) titulaire(s) du rôle, **dans une PR relue par un autre
> membre**. Réponses courtes et précises : 3 à 6 lignes, avec une commande ou un extrait de
> code quand c'est utile. Le post-mortem est rédigé ensemble.

**Équipe** : Nova Pipeline · **Dépôt** : https://github.com/GooodTimesss/pipeline-evenementiel · **Release** : `v1.0.0`

---

## 1. Rôle API — @Ahlclark07

**Q1.** Pourquoi `POST /upload` renvoie-t-il `202 Accepted` et pas `200 OK` ? Que doit faire le client ensuite ?

> `202 Accepted` indique que le dépôt a bien été enregistré et mis en file d'attente, mais que le traitement (analyse du fichier et calcul SHA-256 par le worker) est **asynchrone** et n'est pas encore terminé, contrairement à un `200 OK`. Cela permet de répondre immédiatement même lors d'un pic de dépôts. Le client récupère le `job_id` retourné dans le JSON et interroge ensuite `GET /status/<job_id>` (polling) jusqu'à ce que le statut passe de `PENDING` à `DONE` (ou `FAILED`).

**Q2.** Dans quel ordre l'API écrit-elle dans S3, DynamoDB et SQS ? Que se passerait-il si on envoyait le message SQS **avant** d'écrire `PENDING` ?

> L'API écrit dans l'ordre strict : **1. S3** (`put_object`), **2. DynamoDB** (`put_item` avec `status: "PENDING"`), **3. SQS** (`send_message`). Si le message SQS était publié avant d'écrire `PENDING` dans DynamoDB, un worker rapide pourrait traiter le fichier et écrire `DONE` avant que l'API n'écrive `PENDING`, écrasant ainsi le résultat final (condition de course / *race condition*). De même, publier dans SQS avant S3 exposerait le worker à un fichier absent (`NoSuchKey`).

**Q3.** Comment l'API obtient-elle ses identifiants AWS en compose, puis en Swarm ? Pourquoi garder un « repli » sur les variables d'environnement ?

> La fonction `read_secret(name, env_var)` lit d'abord le fichier monté dans `/run/secrets/<name>` (mode **Swarm**, où Docker monte les secrets en mémoire). Si le fichier est absent (`FileNotFoundError`), elle se replie sur `os.environ.get(env_var)` (mode **compose** avec les identifiants factices Floci, ou tests unitaires `pytest`/`moto`). Garder ce repli permet d'utiliser exactement la même image et le même code en développement, en CI et en production Swarm sans branchement spécifique.

**Q4.** Comparez `docker history` de votre image avant / après le multi-stage. Qu'est-ce qui a disparu de l'image finale, et pourquoi la taille ne baisse-t-elle pas autant qu'espéré ?

> Avant le multi-stage, l'image basée sur `python:3.12.16-trixie` dépassait **1 Go** (toolchain complète, headers, cache `pip`). Après le passage au multi-stage sur `python:3.12.16-slim-trixie` (`pip --no-cache-dir`, copie uniquement de `/opt/venv` et `app.py`), `docker history` donne **195 Mo** (~134 Mo pour la base slim + ~61 Mo pour `/opt/venv`). La taille ne baisse pas davantage car les bibliothèques de base Debian/CPython restent nécessaires et `botocore` embarque les définitions JSON de l'ensemble des services AWS dans `/opt/venv`.

## 2. Rôle Worker — @…

**Q1.** Que se passe-t-il si le worker plante **entre** `receive_message` et `delete_message` ? Le fichier est-il perdu ? Peut-il être traité deux fois ?

> …

**Q2.** Quelle différence faites-vous entre une erreur « définitive » (→ `FAILED`) et une erreur « passagère » (→ retry puis DLQ) ? Donnez un exemple de chaque.

> …

**Q3.** Pourquoi un long polling (`WaitTimeSeconds=10`) plutôt qu'une boucle `receive_message` + `sleep(1)` ?

> …

**Q4.** Avec 2 replicas du worker en Swarm, comment SQS évite-t-il qu'un même message soit traité par les deux en même temps ? Montrez-le avec une requête PromQL.

> …

## 3. Rôle Plateforme — @GooodTimesss

**Q1.** Pourquoi le worker n'est-il **pas** sur le réseau `front` ? Quel risque concret cela évite-t-il ?

> Le worker n'a pas besoin d'être joint par les clients : il ne parle qu'à SQS, S3 et DynamoDB (Floci), qui sont tous sur back. En le gardant hors de front, il n'est pas joignable depuis les services exposés (API, Grafana, Portainer). Si l'un d'eux était compromis, l'attaquant ne pourrait pas atteindre directement le worker ni ses métriques :9100. Cela réduit la surface d'attaque et empêche les mouvements latéraux. Seul Prometheus, présent sur les deux réseaux, peut lire ses métriques.

**Q2.** Named volume ou bind mount : lequel avez-vous utilisé pour quoi, et pourquoi ?

> Named volumes pour les données persistantes : floci-data (/app/data), prometheus-data et grafana-data. Gérés par Docker, ils survivent aux redémarrages (testé : un bucket survit à docker compose restart floci) et fonctionnent aussi en Swarm. Bind mounts en lecture seule (:ro) pour les fichiers de configuration en développement : init-aws.sh, prometheus.yml, le provisioning et le dashboard Grafana, pour qu'une modification dans le dépôt soit prise en compte sans reconstruire d'image. En Swarm, ces fichiers deviennent des configs.

**Q3.** Pourquoi `docker stack deploy` a-t-il besoin d'une registry, alors que `docker compose` non ?

> docker compose construit les images (build:) sur la même machine que celle qui les exécute. docker stack deploy ignore build: : Swarm répartit les tâches sur les nœuds du cluster, et chaque nœud doit télécharger l'image par son nom depuis une registry accessible à tous. D'où la registry locale localhost:5000, dans laquelle swarm-up.sh pousse les images avant le déploiement.

**Q4.** Les Docker secrets n'existent qu'en mode Swarm. Où se trouve le secret dans le conteneur, et en quoi est-ce mieux qu'une variable d'environnement ?

> Dans le conteneur, le secret est un fichier : /run/secrets/aws_access_key_id (et aws_secret_access_key), monté en mémoire et lisible seulement par les services qui le déclarent. C'est mieux qu'une variable d'environnement, qui est visible dans docker inspect, transmise à tous les processus enfants et susceptible de fuiter dans des logs ou un dump. Le secret, lui, est chiffré dans le cluster Swarm et n'apparaît ni dans l'image ni dans stack.yml.

## 4. Rôle CI & Ops — @…

**Q1.** Pourquoi scanner l'image **avant** de la pousser sur GHCR, et pas après ?

> …

**Q2.** Pourquoi la protection de `main` exige-t-elle le job `ci-ok` plutôt que directement `e2e` ? (Indice : que vaut un job *sauté* pour GitHub ?)

> …

**Q3.** Pourquoi Prometheus utilise-t-il `tasks.api` en Swarm et pas `api` ?

> …

**Q4.** Collez une capture (ou la requête PromQL) du panel Grafana le plus utile pendant `./scripts/load.sh`, et expliquez ce qu'il montre.

> …

## 5. Questions d'équipe

**E1.** Décrivez le rolling update de l'API (version affichée par `/healthz` avant/après) et le rollback sur l'image cassée : commandes, durée, y a-t-il eu une coupure ?

> …

**E2.** Quelle modification du contrat (`docs/CONTRAT.md`) avez-vous dû négocier entre rôles ? Lien vers l'issue ou la PR.

> …

**E3.** Quelle review vous a fait trouver un vrai problème ? Lien vers le commentaire.

> …

**E4.** Si vous deviez passer de 1 à 3 nœuds Swarm, que faudrait-il changer (registry, volumes, Floci…) ?

> …

## 6. Post-mortem d'incident (séquence 4)

| | |
|---|---|
| Issue | #… |
| PR de correction | #… |
| Détecté à / résolu à | … / … |

**Résumé** (2 lignes, compréhensible par un non-technicien) :

> …

**Chronologie** :

| Heure | Événement |
|---|---|
| | |

**Cause racine** (les « 5 pourquoi ») :

> …

**Ce qui a bien marché / ce qui a mal marché** :

> …

**Actions pour que ça ne se reproduise pas** (avec un responsable chacune) :

- [ ] …
