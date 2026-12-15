---
title: 'Mesurer la ponctualité des trains SNCF : la chaîne de données'
description: "Comment transformer trois flux SNCF bruts en un entrepôt fiable qui dit, chaque jour, si chaque train est arrivé à l'heure. Premier article d'une série sur le projet train-flow-analysis."
date: 2026-12-13
tags: ['Data Engineering', 'Dagster', 'dbt', 'DuckDB', 'Polars']
---

*Premier article d'une série de trois sur [train-flow-analysis](https://github.com/Alcoz/train-flow-analysis), une plateforme open source qui mesure la ponctualité des trains SNCF et prédit leurs retards. Celui-ci porte sur les données ; les suivants traitent du [machine learning](/articles/serie-sncf-2-machine-learning) et de l'[infrastructure](/articles/serie-sncf-3-infrastructure).*

La question de départ est simple : **tel train est-il arrivé à l'heure ?** Aucune source SNCF n'y répond directement. Les horaires théoriques ne disent rien de ce qui s'est passé, et les données temps réel ne parlent que des trains qui ont quelque chose à signaler. Il faut donc croiser plusieurs flux, les garder dans le temps et définir des règles précises. Cet article présente ces choix.

## Trois flux, trois rythmes

Les données viennent du format [GTFS](https://gtfs.org/documentation/schedule/reference/), le standard des réseaux de transport, en deux variantes :

| Flux | Contenu | Fréquence de collecte |
| --- | --- | --- |
| [GTFS théorique](https://ressources.data.sncf.com/explore/dataset/horaires-sncf/information/) | Archive zip avec les trains prévus, leurs arrêts et leurs jours de circulation | 1 fois par jour, à 10:30 |
| [GTFS-RT, mises à jour de trajet](https://gtfs.org/documentation/realtime/reference/) | Retards prévus en temps réel, arrêt par arrêt (protobuf) | Toutes les 2 minutes |
| GTFS-RT, alertes trafic | Messages de perturbation : travaux, incidents, informations voyageurs | Toutes les 5 minutes |

Le temps réel n'est disponible qu'au moment où on le lit : un snapshot non collecté est perdu. C'est pourquoi la collecte tourne en continu et que tout le reste de la chaîne est conçu pour pouvoir être reconstruit après coup.

## Une architecture Medallion

Le pipeline suit l'[architecture Medallion](https://www.databricks.com/glossary/medallion-architecture), en trois couches de qualité croissante. Toutes sont stockées dans un même bucket Google Cloud Storage, utilisé à travers son API compatible S3 : en local, un serveur MinIO le remplace sans changer une ligne de code.

<figure class="diagram"><svg viewBox="0 0 720 520" role="img" aria-label="Flux de données de la plateforme, des API SNCF à BigQuery" xmlns="http://www.w3.org/2000/svg"><defs><marker id="pipe-a" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path class="d-head" d="M0,0 L10,5 L0,10 z"/></marker></defs><rect class="d-box" x="10" y="10" width="220" height="56" rx="6"/><text class="d-t" x="120.0" y="34.0" text-anchor="middle">GTFS théorique</text><text class="d-s" x="120.0" y="50.0" text-anchor="middle">zip · 1 fois par jour</text><path class="d-line" d="M120,66 L120,108" marker-end="url(#pipe-a)"/><rect class="d-box" x="250" y="10" width="220" height="56" rx="6"/><text class="d-t" x="360.0" y="34.0" text-anchor="middle">GTFS-RT retards</text><text class="d-s" x="360.0" y="50.0" text-anchor="middle">protobuf · toutes les 2 min</text><path class="d-line" d="M360,66 L360,108" marker-end="url(#pipe-a)"/><rect class="d-box" x="490" y="10" width="220" height="56" rx="6"/><text class="d-t" x="600.0" y="34.0" text-anchor="middle">GTFS-RT alertes</text><text class="d-s" x="600.0" y="50.0" text-anchor="middle">protobuf · toutes les 5 min</text><path class="d-line" d="M600,66 L600,108" marker-end="url(#pipe-a)"/><rect class="d-box" x="10" y="110" width="700" height="58" rx="6"/><text class="d-t" x="360.0" y="135.0" text-anchor="middle">Bronze</text><text class="d-s" x="360.0" y="151.0" text-anchor="middle">réponses brutes des API, stockées telles quelles sur S3</text><path class="d-line" d="M360,168 L360,218" marker-end="url(#pipe-a)"/><text class="d-a" x="372" y="198" text-anchor="start">Polars · une partition par jour · J traité à J+1</text><rect class="d-box" x="10" y="220" width="700" height="58" rx="6"/><text class="d-t" x="360.0" y="245.0" text-anchor="middle">Silver</text><text class="d-s" x="360.0" y="261.0" text-anchor="middle">tables Parquet typées · retards et alertes aplatis</text><path class="d-line" d="M360,278 L360,328" marker-end="url(#pipe-a)"/><text class="d-a" x="372" y="308" text-anchor="start">dbt + DuckDB · lecture et écriture directes sur S3</text><rect class="d-box accent" x="10" y="330" width="700" height="58" rx="6"/><text class="d-t" x="360.0" y="355.0" text-anchor="middle">Gold</text><text class="d-s" x="360.0" y="371.0" text-anchor="middle">schéma en étoile · Parquet partitionné par date</text><path class="d-line" d="M120,388 L120,438" marker-end="url(#pipe-a)"/><rect class="d-box" x="10" y="440" width="220" height="56" rx="6"/><text class="d-t" x="120.0" y="464.0" text-anchor="middle">BigQuery</text><text class="d-s" x="120.0" y="480.0" text-anchor="middle">tables externes + vues</text><path class="d-line" d="M360,388 L360,438" marker-end="url(#pipe-a)"/><rect class="d-box" x="250" y="440" width="220" height="56" rx="6"/><text class="d-t" x="360.0" y="464.0" text-anchor="middle">Looker Studio</text><text class="d-s" x="360.0" y="480.0" text-anchor="middle">ponctualité et alertes</text><path class="d-line" d="M600,388 L600,438" marker-end="url(#pipe-a)"/><rect class="d-box ghost" x="490" y="440" width="220" height="56" rx="6"/><text class="d-t" x="600.0" y="464.0" text-anchor="middle">Features ML</text><text class="d-s" x="600.0" y="480.0" text-anchor="middle">prédiction des retards</text><path class="d-line" d="M230,468 L248,468" marker-end="url(#pipe-a)"/></svg><figcaption>Trois flux SNCF traversent les couches Bronze, Silver et Gold avant d&#x27;être exposés dans BigQuery et réutilisés par le modèle de prédiction.</figcaption></figure>

### Bronze : ne rien jeter

Bronze stocke les réponses des API **exactement telles qu'elles arrivent** : l'archive zip du jour et chaque snapshot protobuf. Aucun nettoyage n'est fait à ce stade.

Ce choix coûte un peu de stockage, mais il rend tout le reste réversible. Si une règle métier change, ou si une erreur est découverte dans une transformation, il suffit de reconstruire Silver et Gold à partir de Bronze. Sans cette couche, toute erreur sur le temps réel serait définitive.

### Silver : typer strictement

Silver convertit le brut en tables Parquet avec [Polars](https://pola.rs/) : une table par fichier GTFS, et une ligne par train et par arrêt pour le temps réel. Deux règles guident cette étape :

- **Les identifiants restent des chaînes.** Un identifiant comme `trip_id` ou un code d'arrêt n'est pas un nombre, même s'il en a l'air. Seules les colonnes numériques et dates connues sont converties, et de façon stricte : une valeur inattendue fait échouer la conversion au lieu d'être silencieusement transformée en valeur nulle.
- **Les partitions sont idempotentes.** Chaque jour est une partition. La reconstruire réécrit exactement les mêmes fichiers, ce qui rend les rattrapages (backfills) sans risque.

### Gold : un schéma en étoile sans serveur

Gold est construit par [dbt](https://www.getdbt.com/) sur [DuckDB](https://duckdb.org/). DuckDB lit le Parquet Silver directement sur S3 et y réécrit les tables Gold, grâce à la matérialisation `external` de [dbt-duckdb](https://github.com/duckdb/dbt-duckdb). Il n'y a **aucun serveur de base de données** à maintenir : chaque exécution ouvre un DuckDB en mémoire, calcule une journée et s'arrête.

On obtient un schéma en étoile classique : des dimensions (dates, lignes, alertes) et des tables de faits, dont `fact_train_trips`, une ligne par train et par jour avec son statut et son retard au terminus. Chaque modèle a un **contrat** (colonnes et types attendus) et des **tests** (unicité, non-nullité, valeurs acceptées, relations entre tables). Un modèle qui ne respecte pas son contrat n'est pas publié.

## La date de circulation, pas la date de collecte

Une difficulté a priori anodine a structuré tout le calendrier du pipeline. Un train de nuit parti le lundi soir continue d'envoyer des mises à jour après minuit. Si l'on rangeait les données par date de collecte, son arrivée serait comptée le mardi.

Les données temps réel sont donc rangées par **date de circulation**. En conséquence, le jour J ne peut être construit qu'une fois la nuit passée : le traitement tourne à **03:00 pour la veille**, en lisant aussi les snapshots collectés après minuit.

## Qu'est-ce qu'un train « supprimé » ?

C'est la règle la plus intéressante du projet. Pour calculer un taux de suppression, il faut un dénominateur : le nombre de trains **annoncés**. Or la SNCF retire des trains du GTFS avant leur jour de circulation, et un train retiré n'apparaît plus nulle part dans le fichier du jour.

La solution consiste à comparer les **30 dernières versions** du GTFS. Un train présent dans une version antérieure mais absent ensuite a été retiré. Reste à savoir quand ce retrait compte comme une suppression subie par les voyageurs, et quand il relève d'une simple modification de plan de transport. Plutôt que de fixer un seuil arbitraire, je l'ai mesuré sur 279 trains retirés :

<figure class="diagram"><svg viewBox="0 0 720 230" role="img" aria-label="Répartition de 279 trains retirés du GTFS selon le délai avant leur jour de circulation" xmlns="http://www.w3.org/2000/svg"><defs><marker id="rm-a" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path class="d-head" d="M0,0 L10,5 L0,10 z"/></marker></defs><text class="d-t" x="178" y="46" text-anchor="end">0 à 2 jours avant J</text><rect class="d-bar-accent" x="190" y="28" width="320.0" height="28" rx="3"/><text class="d-t" x="520.0" y="47" text-anchor="start">162 trains</text><text class="d-a" x="520.0" y="63" text-anchor="start">→ supprimé tardivement</text><text class="d-t" x="178" y="108" text-anchor="end">3 à 13 jours avant J</text><rect class="d-bar-muted" x="190" y="90" width="7.901234567901234" height="28" rx="3"/><text class="d-t" x="207.90123456790124" y="109" text-anchor="start">4 trains</text><text class="d-t" x="178" y="170" text-anchor="end">14 à 28 jours avant J</text><rect class="d-bar-sage" x="190" y="152" width="231.11111111111111" height="28" rx="3"/><text class="d-t" x="431.1111111111111" y="171" text-anchor="start">117 trains</text><text class="d-a" x="431.1111111111111" y="187" text-anchor="start">→ déprogrammé</text><line class="d-rule" x1="190" y1="10" x2="190" y2="206" /></svg><figcaption>Les retraits forment deux groupes nets : tout seuil entre J-3 et J-13 donne le même classement. Mesuré sur les jours du 7 au 14 octobre 2026.</figcaption></figure>

Les retraits se répartissent en deux groupes bien séparés. D'où la règle :

| Statut | Règle |
| --- | --- |
| Prévu | Présent dans le GTFS du jour J |
| Supprimé tardivement | Retiré moins de 3 jours avant J, ou dernier statut temps réel `CANCELED` |
| Déprogrammé | Retiré 3 jours ou plus avant J |

Le temps réel a toujours le dernier mot : un train retiré du GTFS mais vu en circulation est compté comme prévu, puisqu'il a roulé. Par exemple, le samedi 10 octobre 2026 compte 6 385 trains prévus, 66 supprimés tardivement et 2 déprogrammés, soit 6 453 trains annoncés.

Le retard, lui, est mesuré au **terminus effectif** : le dernier arrêt réellement desservi. Un train limité en cours de route reste ainsi compté, au lieu de disparaître des statistiques.

## Classer les alertes par leur texte

Le standard GTFS-RT prévoit des champs `cause` et `effect` pour chaque alerte. En pratique, sur ce flux, `effect` vaut toujours `UNKNOWN_EFFECT` et `cause` ne prend que deux valeurs, dont « autre cause ». Ces champs ne permettent donc pas de savoir pourquoi un train est perturbé.

Les alertes sont donc classées **à partir de leur texte**, avec une table de règles versionnée comme un seed dbt. Chaque règle est une expression régulière appliquée au titre et à la description, mis en minuscules et sans accents. Quand plusieurs règles correspondent, la priorité décide, avec un principe simple : **une cause l'emporte sur sa conséquence**. « Un vol de câbles génère des anomalies de signalisation » est classé en sûreté / malveillance, et non en panne de signalisation.

Sur 5 413 alertes collectées du 7 au 15 octobre 2026, une raison précise est trouvée pour 93 % des incidents. Une hausse de la catégorie « autre » sert de signal : la SNCF a probablement introduit un nouveau format de message, et il faut ajouter une règle.

## Rattacher une alerte aux bons trains

Une alerte liste des **numéros de train** et **une seule période d'activité**, sans dire quel jour chaque numéro est concerné. Il faut donc croiser ces numéros avec les trains réellement prévus chaque jour.

<figure class="diagram"><svg viewBox="0 0 720 150" role="img" aria-label="Rattachement d&#x27;une alerte aux trains concernés" xmlns="http://www.w3.org/2000/svg"><defs><marker id="al-a" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path class="d-head" d="M0,0 L10,5 L0,10 z"/></marker></defs><rect class="d-box" x="10" y="30" width="165" height="70" rx="6"/><text class="d-t" x="92.5" y="61.0" text-anchor="middle">112 numéros</text><text class="d-s" x="92.5" y="77.0" text-anchor="middle">listés par l&#x27;alerte</text><path class="d-line" d="M175,65 L188,65" marker-end="url(#al-a)"/><rect class="d-box" x="190" y="30" width="165" height="70" rx="6"/><text class="d-t" x="272.5" y="61.0" text-anchor="middle">× 8 jours</text><text class="d-s" x="272.5" y="77.0" text-anchor="middle">période active couverte</text><path class="d-line" d="M355,65 L368,65" marker-end="url(#al-a)"/><rect class="d-box" x="370" y="30" width="165" height="70" rx="6"/><text class="d-t" x="452.5" y="61.0" text-anchor="middle">896 combinaisons</text><text class="d-s" x="452.5" y="77.0" text-anchor="middle">numéro × jour</text><path class="d-line" d="M535,65 L548,65" marker-end="url(#al-a)"/><rect class="d-box accent" x="550" y="30" width="165" height="70" rx="6"/><text class="d-t" x="632.5" y="61.0" text-anchor="middle">564 trains</text><text class="d-s" x="632.5" y="77.0" text-anchor="middle">prévus ce jour-là</text><text class="d-s" x="360" y="130" text-anchor="middle">jointure avec les trains planifiés du GTFS, dans la même version</text></svg><figcaption>Exemple de l&#x27;alerte « Weekends du samedi au dimanche… » sur 8 jours : 332 combinaisons ne correspondent à aucun train qui circule.</figcaption></figure>

Deux détails comptent. D'abord, on utilise la version de l'alerte **du jour J**, car la SNCF retire au fil du temps les numéros des trains déjà passés : avec la dernière version, un train touché le 7 octobre ne serait plus compté. Ensuite, la jointure se fait **dans la même version du GTFS**, car les identifiants de service changent d'une version à l'autre.

## Exposer sans dupliquer

Les tables Gold sont exposées dans BigQuery sous forme de **tables externes** : BigQuery lit directement les fichiers Parquet du bucket au moment de la requête. Une nouvelle journée est visible sans rechargement, et il n'y a pas de copie à synchroniser. Des vues hebdomadaires alimentent un rapport Looker Studio.

Les taux hebdomadaires sont calculés comme des **rapports de sommes** (total des trains supprimés sur total des trains annoncés), et non comme des moyennes de taux journaliers. Ainsi, un dimanche avec peu de trains ne pèse pas autant qu'un lundi chargé.

## Ce que je retiens

- **Garder le brut** est le meilleur investissement d'un pipeline temps réel : il transforme les erreurs en simples recalculs.
- **Mesurer avant de fixer un seuil** : le seuil de 3 jours vient des données, pas d'une intuition.
- **Documenter les règles métier à côté du code** : chaque indicateur a sa définition, son statut et ses limites connues dans le dépôt.

Des limites restent identifiées. Les alertes travaux ont souvent une période très large (tous les week-ends sur plusieurs semaines), ce qui surestime les trains touchés. Les trains ajoutés en temps réel n'ont pas de ligne associée. Ces points sont suivis comme des tickets.

Le [prochain article](/articles/serie-sncf-2-machine-learning) montre comment ces tables Gold servent à prédire, chaque matin, quels trains risquent d'arriver en retard.

## Sources

- [Code du projet train-flow-analysis](https://github.com/Alcoz/train-flow-analysis) et sa documentation des règles métier
- [Référence GTFS Schedule](https://gtfs.org/documentation/schedule/reference/) et [référence GTFS Realtime](https://gtfs.org/documentation/realtime/reference/)
- [Horaires SNCF en open data](https://ressources.data.sncf.com/explore/dataset/horaires-sncf/information/) et [transport.data.gouv.fr](https://transport.data.gouv.fr/)
- [Architecture Medallion, Databricks](https://www.databricks.com/glossary/medallion-architecture)
- [dbt-duckdb, matérialisation external](https://github.com/duckdb/dbt-duckdb)
