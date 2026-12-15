---
title: "Faire tourner une plateforme de données seul : l'infrastructure du projet SNCF"
description: "Docker Compose sur un serveur, déploiement continu vérifié, alertes qui ne crient pas au loup : comment train-flow-analysis tourne en production, et pourquoi pas (encore) Kubernetes."
date: 2026-12-15
tags: ['MLOps', 'DevOps', 'Docker', 'GitHub Actions', 'Dagster']
---

*Dernier article d'une série de trois sur [train-flow-analysis](https://github.com/Alcoz/train-flow-analysis). Les précédents décrivent la [chaîne de données](/articles/serie-sncf-1-donnees) et le [machine learning](/articles/serie-sncf-2-machine-learning).*

Une plateforme qui collecte des données temps réel a une contrainte forte : **elle ne peut pas s'arrêter**. Un snapshot SNCF non collecté est perdu pour toujours. En même temps, il s'agit d'un projet personnel, maintenu par une seule personne, avec un budget réduit. L'infrastructure cherche donc un équilibre : fiable et observable, sans complexité inutile.

## Le choix de départ : un serveur et Docker Compose

Kubernetes est souvent le réflexe pour une plateforme de données. Ici, la charge est modeste : quelques collectes toutes les deux à cinq minutes, des traitements quotidiens de quelques minutes, un entraînement hebdomadaire. Un cluster aurait surtout ajouté du coût et de l'administration.

Toute la plateforme tourne donc sur **un serveur, avec Docker Compose**. Ce choix est viable grâce à une propriété importante : **les données ne vivent pas sur le serveur**. Bronze, Silver, Gold, les datasets et les rapports de monitoring sont dans un bucket Google Cloud Storage. Seules les métadonnées de Dagster (historique des runs) sont dans un PostgreSQL local. Si le serveur disparaît, on en reconstruit un autre à partir du dépôt sans perdre de données.

<figure class="diagram"><svg viewBox="0 0 720 420" role="img" aria-label="Architecture de déploiement : conteneurs sur un serveur et services externes" xmlns="http://www.w3.org/2000/svg"><defs><marker id="ar-a" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path class="d-head" d="M0,0 L10,5 L0,10 z"/></marker></defs><rect class="d-box ghost" x="10" y="10" width="470" height="320" rx="6"/><text class="d-t" x="245.0" y="174.0" text-anchor="middle"></text><text class="d-a" x="24" y="32" text-anchor="start">SERVEUR · DOCKER COMPOSE</text><rect class="d-box" x="30" y="50" width="200" height="60" rx="6"/><text class="d-t" x="130.0" y="76.0" text-anchor="middle">dagster_webserver</text><text class="d-s" x="130.0" y="92.0" text-anchor="middle">interface · :3000</text><rect class="d-box" x="260" y="50" width="200" height="60" rx="6"/><text class="d-t" x="360.0" y="76.0" text-anchor="middle">dagster_daemon</text><text class="d-s" x="360.0" y="92.0" text-anchor="middle">schedules · sensors</text><rect class="d-box" x="30" y="150" width="200" height="60" rx="6"/><text class="d-t" x="130.0" y="176.0" text-anchor="middle">dagster_postgres</text><text class="d-s" x="130.0" y="192.0" text-anchor="middle">runs · événements</text><rect class="d-box accent" x="260" y="150" width="200" height="70" rx="6"/><text class="d-t" x="360.0" y="173.0" text-anchor="middle">train_orchestrator</text><text class="d-s" x="360.0" y="189.0" text-anchor="middle">code gRPC :4000</text><text class="d-s" x="360.0" y="205.0" text-anchor="middle">+ exécution des runs</text><rect class="d-box" x="30" y="250" width="200" height="60" rx="6"/><text class="d-t" x="130.0" y="276.0" text-anchor="middle">evidently_ui</text><text class="d-s" x="130.0" y="292.0" text-anchor="middle">rapports · :8000</text><path class="d-line" d="M130,110 L130,150"/><path class="d-line" d="M360,110 L360,148" marker-end="url(#ar-a)"/><path class="d-line" d="M230,100 L300,148" marker-end="url(#ar-a)"/><path class="d-line" d="M260,185 L232,185" marker-end="url(#ar-a)"/><text class="d-s" x="345" y="268" text-anchor="middle">images reconstruites</text><text class="d-s" x="345" y="282" text-anchor="middle">à chaque déploiement</text><rect class="d-box" x="530" y="20" width="180" height="54" rx="6"/><text class="d-t" x="620.0" y="43.0" text-anchor="middle">API SNCF</text><text class="d-s" x="620.0" y="59.0" text-anchor="middle">GTFS · GTFS-RT</text><rect class="d-box" x="530" y="90" width="180" height="54" rx="6"/><text class="d-t" x="620.0" y="113.0" text-anchor="middle">Databricks</text><text class="d-s" x="620.0" y="129.0" text-anchor="middle">MLflow · Unity Catalog</text><rect class="d-box sage" x="530" y="160" width="180" height="54" rx="6"/><text class="d-t" x="620.0" y="183.0" text-anchor="middle">Bucket GCS</text><text class="d-s" x="620.0" y="199.0" text-anchor="middle">Bronze → Gold · ML</text><rect class="d-box" x="530" y="230" width="180" height="54" rx="6"/><text class="d-t" x="620.0" y="253.0" text-anchor="middle">BigQuery</text><text class="d-s" x="620.0" y="269.0" text-anchor="middle">tables externes · Looker</text><rect class="d-box" x="530" y="300" width="180" height="54" rx="6"/><text class="d-t" x="620.0" y="323.0" text-anchor="middle">Discord</text><text class="d-s" x="620.0" y="339.0" text-anchor="middle">alertes</text><path class="d-line" d="M460,160 L528,40" marker-end="url(#ar-a)"/><path class="d-line" d="M460,170 L528,112" marker-end="url(#ar-a)"/><path class="d-line" d="M460,185 L528,187" marker-end="url(#ar-a)"/><path class="d-line" d="M460,210 L528,322" marker-end="url(#ar-a)" stroke-dasharray="4 4"/><path class="d-line" d="M620,214 L620,228" marker-end="url(#ar-a)"/><text class="d-s" x="612" y="225" text-anchor="end">lecture directe</text><rect class="d-box" x="10" y="352" width="220" height="56" rx="6"/><text class="d-t" x="120.0" y="376.0" text-anchor="middle">Poste de travail</text><text class="d-s" x="120.0" y="392.0" text-anchor="middle">tunnel SSH</text><path class="d-line" d="M130,352 L130,312" marker-end="url(#ar-a)" stroke-dasharray="4 4"/><path class="d-line" d="M60,352 L60,340 L20,340 L20,80 L28,80" marker-end="url(#ar-a)" stroke-dasharray="4 4"/><text class="d-s" x="250" y="385" text-anchor="start">interfaces consultées uniquement par tunnel SSH</text></svg><figcaption>Cinq conteneurs sur un seul serveur. Les données vivent hors du serveur, dans un bucket : le serveur peut être reconstruit sans rien perdre.</figcaption></figure>

## Séparer le code de l'orchestrateur

[Dagster](https://dagster.io/docs) est découpé en plusieurs conteneurs aux rôles distincts :

- **`train_orchestrator`** contient le code du projet (assets, jobs, dbt, modèles) et l'expose en gRPC. C'est aussi là que les runs s'exécutent.
- **`dagster_webserver`** fournit l'interface, et **`dagster_daemon`** déclenche les schedules et les sensors. Ces deux conteneurs ne contiennent que Dagster, pas le code métier.
- **`dagster_postgres`** stocke les runs et les événements.

Cette séparation permet de redéployer le code sans toucher à l'orchestrateur. Elle a un piège : le code et le webserver doivent utiliser **exactement la même version de Dagster**, car ils partagent le schéma de la base. Un test unitaire compare les versions fixées dans le Dockerfile du webserver à celles du lockfile Python, et échoue dès qu'elles divergent. Une incompatibilité qui serait apparue en production est ainsi détectée en CI.

Les dépendances de démarrage sont explicites : PostgreSQL a un healthcheck, et le webserver ne démarre que lorsque la base et le serveur de code répondent. Un redémarrage complet de la machine remet donc tout en route dans le bon ordre, sans intervention.

## Un déploiement qui se vérifie lui-même

<figure class="diagram"><svg viewBox="0 0 720 340" role="img" aria-label="Pipeline d&#x27;intégration et de déploiement continus" xmlns="http://www.w3.org/2000/svg"><defs><marker id="ci-a" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path class="d-head" d="M0,0 L10,5 L0,10 z"/></marker></defs><rect class="d-box ghost" x="10" y="10" width="582" height="96" rx="8"/><text class="d-a" x="578" y="29" text-anchor="end">GITHUB ACTIONS</text><rect class="d-box" x="24" y="40" width="128" height="52" rx="6"/><text class="d-t" x="88" y="62" text-anchor="middle">push main</text><text class="d-s" x="88" y="78" text-anchor="middle">GitHub</text><path class="d-line" d="M152,66 L164,66" marker-end="url(#ci-a)"/><rect class="d-box" x="166" y="40" width="128" height="52" rx="6"/><text class="d-t" x="230" y="62" text-anchor="middle">Lint</text><text class="d-s" x="230" y="78" text-anchor="middle">Ruff</text><path class="d-line" d="M294,66 L306,66" marker-end="url(#ci-a)"/><rect class="d-box" x="308" y="40" width="128" height="52" rx="6"/><text class="d-t" x="372" y="62" text-anchor="middle">Tests</text><text class="d-s" x="372" y="78" text-anchor="middle">pytest · S3 simulé</text><path class="d-line" d="M436,66 L448,66" marker-end="url(#ci-a)"/><rect class="d-box accent" x="450" y="40" width="128" height="52" rx="6"/><text class="d-t" x="514" y="62" text-anchor="middle">deploy.sh</text><text class="d-s" x="514" y="78" text-anchor="middle">par SSH</text><path class="d-line" d="M514,92 L514,123 L86,123 L86,168" marker-end="url(#ci-a)"/><rect class="d-box ghost" x="10" y="140" width="700" height="96" rx="8"/><text class="d-a" x="696" y="159" text-anchor="end">SUR LE SERVEUR</text><rect class="d-box" x="24" y="170" width="124" height="52" rx="6"/><text class="d-t" x="86" y="192" text-anchor="middle">git reset</text><text class="d-s" x="86" y="208" text-anchor="middle">--hard upstream</text><path class="d-line" d="M148,196 L159,196" marker-end="url(#ci-a)"/><rect class="d-box" x="161" y="170" width="124" height="52" rx="6"/><text class="d-t" x="223" y="192" text-anchor="middle">compose build</text><text class="d-s" x="223" y="208" text-anchor="middle">images</text><path class="d-line" d="M285,196 L296,196" marker-end="url(#ci-a)"/><rect class="d-box" x="298" y="170" width="124" height="52" rx="6"/><text class="d-t" x="360" y="192" text-anchor="middle">compose up -d</text><text class="d-s" x="360" y="208" text-anchor="middle">conteneurs</text><path class="d-line" d="M422,196 L433,196" marker-end="url(#ci-a)"/><rect class="d-box" x="435" y="170" width="124" height="52" rx="6"/><text class="d-t" x="497" y="192" text-anchor="middle">prune</text><text class="d-s" x="497" y="208" text-anchor="middle">images · cache</text><path class="d-line" d="M559,196 L570,196" marker-end="url(#ci-a)"/><rect class="d-box" x="572" y="170" width="124" height="52" rx="6"/><text class="d-t" x="634" y="192" text-anchor="middle">Vérification</text><text class="d-s" x="634" y="208" text-anchor="middle">post_deploy_check</text><path class="d-line" d="M634,222 L634,266" marker-end="url(#ci-a)"/><rect class="d-box sage" x="435" y="268" width="261" height="62" rx="6"/><text class="d-t" x="565.5" y="287" text-anchor="middle">Discord</text><text class="d-s" x="565.5" y="304" text-anchor="middle">✅ déploiement OK + schedules actifs</text><text class="d-s" x="565.5" y="320" text-anchor="middle">🔴 KO + étape en échec</text><path class="d-line" d="M360,222 L360,299 L433,299" marker-end="url(#ci-a)" stroke-dasharray="4 4"/><text class="d-s" x="350" y="293" text-anchor="end">tout échec d&#x27;une étape</text><text class="d-s" x="350" y="307" text-anchor="end">(trap ERR)</text></svg><figcaption>Un push sur la branche principale aboutit soit à un message de succès vérifié, soit à un message d&#x27;échec qui nomme l&#x27;étape fautive.</figcaption></figure>

Chaque push sur la branche principale déclenche un workflow [GitHub Actions](https://docs.github.com/actions) en trois temps : lint avec Ruff, une cinquantaine de tests pytest (le stockage S3 est simulé avec moto), puis le déploiement par SSH. Les secrets (clé SSH, hôte, chemin) restent dans les secrets GitHub ; les variables d'environnement de production restent dans un fichier `.env` sur le serveur, jamais dans le dépôt.

Trois choix rendent ce déploiement robuste :

- **Le serveur est un miroir.** Il ne fait pas de `git pull`, qui peut refuser des branches divergentes après un historique réécrit, mais un `git reset --hard` sur la branche distante. Le serveur reflète toujours exactement le dépôt.
- **Chaque échec est nommé.** Le script de déploiement intercepte toute erreur (`trap ERR`) et envoie sur Discord l'étape qui a échoué : récupération du code, build, démarrage ou nettoyage.
- **« Déployé » veut dire « vérifié ».** Après le démarrage, un script attend que les cinq conteneurs tournent, puis interroge l'API GraphQL de Dagster pour vérifier que le code est bien chargé. Un conteneur peut en effet tourner alors que le code plante à l'import. Le message de succès indique aussi combien de schedules sont actifs : une base neuve démarre avec tous les schedules arrêtés, et c'est une erreur facile à manquer.

## Des alertes qui ne crient pas au loup

Une supervision trop bavarde finit ignorée. Les collectes tournent toutes les deux minutes : une alerte par échec inonderait le canal lors de la moindre panne de l'API SNCF. Les règles sont donc :

- **Un message au premier échec d'un job, et un au retour à la normale.** Pas un par run en échec.
- **Une alerte par absence de signal.** Si le daemon Dagster se bloque, aucun job ne tourne, donc aucun ne peut échouer, et rien ne se passe. Pour détecter ce silence, chaque run planifié réussi envoie un ping à [Healthchecks.io](https://healthchecks.io/docs/), qui alerte quand les pings cessent.
- **Les sensors d'alerte démarrent seuls.** Un sensor de supervision arrêté par erreur échouerait silencieusement, ce qui est précisément ce qu'il doit empêcher.

Le monitoring du modèle (décrit dans l'[article précédent](/articles/serie-sncf-2-machine-learning)) passe par le même canal Discord.

## L'hygiène d'une plateforme qui tourne en continu

Certains problèmes n'apparaissent qu'après quelques semaines de production. Ils ont chacun reçu une règle explicite :

| Problème | Cause | Règle mise en place |
| --- | --- | --- |
| Base Dagster qui grossit sans limite | Les collectes lancent environ 1 000 runs par jour, que Dagster conserve indéfiniment | Job quotidien qui purge les runs de collecte de plus de 14 jours ; rétention limitée des ticks de schedules et de sensors |
| Collectes retardées pendant un rattrapage | Un backfill lance un run par jour à recalculer, qui partagent le conteneur avec les collectes | Limites de concurrence : 4 runs de backfill à la fois, et 1 seul pour le calcul lourd des séries temporelles |
| Disque saturé par les logs | Logs Docker sans limite | Rotation à 3 fichiers de 10 Mo par conteneur |
| Disque saturé par les images | Une nouvelle image à chaque déploiement | Nettoyage des images inutilisées et du cache de build de plus de 7 jours |

La règle de concurrence illustre bien la priorité du projet : **les collectes passent avant tout**, car un recalcul peut attendre, mais un snapshot manqué ne se rattrape pas.

Les interfaces (Dagster et Evidently) sont consultées par un tunnel SSH ; celle d'Evidently n'écoute que sur l'interface locale du serveur.

## Les limites, assumées

Ce choix d'architecture a des limites connues :

- **Un seul serveur** reste un point de défaillance unique pour la collecte : s'il tombe, les snapshots de la panne sont perdus, même si toutes les données déjà collectées sont à l'abri.
- **Les runs partagent le conteneur du code.** Un entraînement gourmand peut ralentir les collectes. Un lanceur qui démarre un conteneur par run est déjà préparé dans la configuration, mais pas encore activé.
- **L'infrastructure n'est pas décrite en code.** Le serveur et le bucket ont été créés à la main.

La suite logique est d'**exécuter la plateforme sur Kubernetes**, avec une infrastructure décrite en Terraform : un pod par run, une haute disponibilité pour la collecte, et un environnement reproductible de zéro. Ce sera le sujet d'un prochain article.

## Ce que je retiens

- **Dimensionner l'infrastructure au besoin réel.** Docker Compose sur un serveur suffit tant que les données vivent ailleurs.
- **Un déploiement n'est terminé que quand il est vérifié**, et un échec doit dire où il s'est produit.
- **Superviser aussi le silence**, pas seulement les erreurs.

## Sources

- [Code du projet train-flow-analysis](https://github.com/Alcoz/train-flow-analysis) : `docker-compose.yaml`, `deploy.sh`, `post_deploy_check.sh`, `orchestration-dagster/dagster.yaml`
- [Documentation Dagster](https://dagster.io/docs)
- [Documentation GitHub Actions](https://docs.github.com/actions)
- [Documentation Healthchecks.io](https://healthchecks.io/docs/)
- [Documentation Docker Compose](https://docs.docker.com/compose/)
