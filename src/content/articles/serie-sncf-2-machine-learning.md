---
title: 'Prédire les retards SNCF : un modèle qui se réentraîne et se surveille seul'
description: "Features sans fuite de données, baselines, champion et challenger, monitoring du lendemain : la partie machine learning du projet train-flow-analysis et les choix qui la structurent."
date: 2026-12-14
tags: ['Machine Learning', 'MLOps', 'MLflow', 'XGBoost', 'Evidently']
---

*Deuxième article d'une série de trois sur [train-flow-analysis](https://github.com/Alcoz/train-flow-analysis). Le [premier](/articles/serie-sncf-1-donnees) décrit la chaîne de données ; le [troisième](/articles/serie-sncf-3-infrastructure) l'infrastructure.*

Une fois que l'on sait mesurer le retard de chaque train, une question suit naturellement : **peut-on prévoir, le matin, quels trains arriveront en retard ?** Cet article présente la partie machine learning du projet. Elle accorde moins d'importance au choix de l'algorithme qu'à ce qui l'entoure : des données sans fuite, des points de comparaison honnêtes, et une mise à jour du modèle qui ne casse rien.

## Le problème, formulé simplement

Pour chaque train du jour J, le modèle répond par oui ou non : **arrivera-t-il au terminus avec 5 minutes de retard ou plus ?** C'est une classification binaire, faite une fois par jour, avant le départ des premiers trains.

Ce cadrage est volontairement modeste. Prédire le retard exact, en minutes, serait plus ambitieux, mais une alerte « risque de retard » est déjà utile, et elle est plus facile à évaluer et à expliquer.

## Des features sans fuite de données

Le piège principal d'un modèle de prévision est la **fuite de données** : entraîner le modèle avec une information qu'il n'aura pas au moment de prédire. Ses scores sont alors excellents en test et décevants en production.

La règle adoptée est stricte : **rien du jour J n'entre dans les features**. Elles sont calculées par un modèle dbt, `ml_delay_features`, à partir des tables Gold décrites dans le premier article.

<figure class="diagram"><svg viewBox="0 0 720 270" role="img" aria-label="Découpage temporel des données et fenêtre des features" xmlns="http://www.w3.org/2000/svg"><defs><marker id="tl-a" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path class="d-head" d="M0,0 L10,5 L0,10 z"/></marker></defs><text class="d-a" x="10" y="20" text-anchor="start">DÉCOUPAGE DU DATASET (PAR DATE)</text><rect class="d-bar-muted" x="10" y="32" width="440" height="34" rx="3"/><rect class="d-bar-sage" x="454" y="32" width="160" height="34" rx="3"/><rect class="d-bar-accent" x="618" y="32" width="92" height="34" rx="3"/><text class="d-t" x="230" y="54" text-anchor="middle">entraînement · depuis le 13/10/2026</text><text class="d-s" x="534" y="84" text-anchor="middle">validation · 14 jours</text><text class="d-s" x="664" y="84" text-anchor="middle">test · 7 jours</text><text class="d-s" x="230" y="84" text-anchor="middle">premier jour avec 28 jours d&#x27;historique</text><text class="d-a" x="10" y="128" text-anchor="start">CE QUE LE MODÈLE VOIT POUR UN JOUR J</text><rect class="d-band" x="10" y="140" width="520" height="30" rx="3"/><text class="d-t" x="270" y="160" text-anchor="middle">historique du train et de sa ligne : J-28 à J-1</text><rect class="d-band" x="440" y="176" width="90" height="26" rx="3"/><text class="d-s" x="485" y="193" text-anchor="middle">alertes J-1</text><rect class="d-band" x="330" y="208" width="200" height="26" rx="3"/><text class="d-s" x="430" y="225" text-anchor="middle">dernier GTFS publié avant J</text><line class="d-rule" x1="538" y1="134" x2="538" y2="250" style="stroke:var(--accent);stroke-width:1.6"/><rect class="d-box accent" x="550" y="150" width="160" height="44" rx="6"/><text class="d-t" x="630.0" y="176.0" text-anchor="middle">Prédiction pour J</text><rect class="d-box" x="550" y="204" width="160" height="44" rx="6"/><text class="d-t" x="630.0" y="222.0" text-anchor="middle">Cible connue à J+1</text><text class="d-s" x="630.0" y="238.0" text-anchor="middle">retard ≥ 5 min</text><text class="d-a" x="538" y="264" text-anchor="middle">début de J</text></svg><figcaption>Rien de ce qui se passe le jour J n&#x27;entre dans les features : le modèle est entraîné avec exactement l&#x27;information qu&#x27;il aura au moment de prédire.</figcaption></figure>

On trouve quatre familles de variables, 23 au total :

| Famille | Exemples | Source |
| --- | --- | --- |
| Plan de transport | jour de la semaine, heure de départ, durée prévue, nombre d'arrêts, type de train (TER, TGV INOUI…), coordonnées de l'origine et du terminus | Dernier GTFS publié avant J |
| Historique du train | taux de retard sur 7 et 28 jours, retard moyen, taux de suppression, dernier retard connu, jours depuis la dernière circulation | Trains de J-28 à J-1 |
| Historique de la ligne et du réseau | taux de retard de la ligne sur 1, 7 et 28 jours, taux de retard du réseau la veille | Trains de J-28 à J-1 |
| Perturbations | nombre d'alertes la veille sur le train et sur sa ligne | Alertes de J-1 |

Deux détails évitent des erreurs discrètes :

- **On utilise la version du GTFS disponible le matin de J**, et non celle publiée plus tard, qui pourrait déjà refléter des suppressions.
- **Une donnée absente reste absente.** Un train nouveau n'a pas d'historique : son taux de retard est nul (au sens de `NULL`), pas égal à zéro. De même, avant le début de la collecte des alertes, le nombre d'alertes est inconnu et non « zéro alerte ». Confondre les deux apprendrait au modèle qu'un nouveau train est toujours ponctuel.

La cible n'est pas stockée avec les features : elle est jointe au moment de construire le jeu d'entraînement, à partir des retards réels de J. La partition des features peut ainsi être calculée dès 04:00, avant que les trains ne circulent.

## Des datasets versionnés et figés

Chaque lundi, un nouveau jeu d'entraînement est construit et **figé** : trois fichiers Parquet (entraînement, validation, test), rangés sous un numéro de version. Le découpage est **temporel** : les 7 derniers jours servent de test, les 14 précédents de validation, et tout le reste d'entraînement. Un découpage aléatoire mélangerait le passé et l'avenir, ce qui ne correspond pas à l'usage réel du modèle.

Chaque version est tracée dans [MLflow](https://mlflow.org/docs/latest/ml/model-registry/) avec ses plages de dates, son schéma et une empreinte (digest) de chaque fichier. Chaque modèle enregistré garde aussi dans ses métadonnées la version du dataset qui l'a produit. On peut donc toujours répondre à la question « sur quelles données ce modèle a-t-il appris ? ».

## Battre des règles simples avant de battre d'autres modèles

Un score F1, pris seul, ne dit rien tant qu'on ne sait pas ce qu'obtient une règle de bon sens. Avant tout modèle, cinq **baselines** sont donc calculées :

- tout prédire en retard (le score sans aucune information) ;
- prédire en retard un train dont le taux de retard sur 28 jours dépasse 0,5 (à défaut, celui de sa ligne ou du réseau) ;
- la même règle avec le seuil qui maximise le F1 ;
- prédire en retard un train plus souvent en retard ces 7 derniers jours que sur 28 jours ;
- la même comparaison au niveau de la ligne.

Quatre modèles sont ensuite entraînés : régression logistique, forêt aléatoire, `HistGradientBoosting` de scikit-learn et XGBoost. Les deux premiers n'acceptent pas les valeurs manquantes : elles sont remplacées par la médiane, et une colonne indique au modèle que la valeur manquait. Les deux derniers gèrent les valeurs manquantes nativement.

### Choisir le seuil, pas seulement le modèle

Un classifieur produit une probabilité ; c'est le seuil qui transforme cette probabilité en décision. Le seuil par défaut, 0,5, convient rarement à un problème déséquilibré comme celui-ci. Pour chaque modèle, le seuil retenu est celui qui maximise le F1 **sur la validation**.

Le modèle sauvegardé embarque ce seuil grâce à [`FixedThresholdClassifier`](https://scikit-learn.org/stable/modules/generated/sklearn.model_selection.FixedThresholdClassifier.html) de scikit-learn : son `predict()` renvoie directement « en retard » ou « à l'heure ». Le seuil ne peut donc pas être perdu ou mal recopié entre l'entraînement et la production.

Le jeu de test n'est utilisé qu'une fois, sur le meilleur modèle, pour une mesure finale. Aucune décision n'est prise à partir de lui, sinon il deviendrait un second jeu de validation.

## Champion et challenger

Réentraîner chaque semaine ne doit pas vouloir dire remplacer le modèle chaque semaine. Le meilleur modèle de l'entraînement devient un **challenger**, et il ne remplace le modèle en production, le **champion**, que s'il passe trois tests :

<figure class="diagram"><svg viewBox="0 0 720 212" role="img" aria-label="Règles de promotion du challenger au rang de champion" xmlns="http://www.w3.org/2000/svg"><defs><marker id="gt-a" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path class="d-head" d="M0,0 L10,5 L0,10 z"/></marker></defs><rect class="d-box" x="10" y="20" width="120" height="60" rx="6"/><text class="d-t" x="70.0" y="54.0" text-anchor="middle">Challenger</text><path class="d-line" d="M130,50 L153,50" marker-end="url(#gt-a)"/><rect class="d-box" x="155" y="20" width="150" height="60" rx="6"/><text class="d-t" x="230.0" y="46.0" text-anchor="middle">F1 validation</text><text class="d-s" x="230.0" y="62.0" text-anchor="middle">&gt; meilleure baseline ?</text><path class="d-line" d="M305,50 L323,50" marker-end="url(#gt-a)"/><path class="d-line" d="M230,80 L230,140" marker-end="url(#gt-a)"/><text class="d-a" x="238" y="115" text-anchor="start">non</text><rect class="d-box" x="325" y="20" width="150" height="60" rx="6"/><text class="d-t" x="400.0" y="46.0" text-anchor="middle">F1 validation</text><text class="d-s" x="400.0" y="62.0" text-anchor="middle">&gt; champion actuel ?</text><path class="d-line" d="M475,50 L493,50" marker-end="url(#gt-a)"/><path class="d-line" d="M400,80 L400,140" marker-end="url(#gt-a)"/><text class="d-a" x="408" y="115" text-anchor="start">non</text><rect class="d-box" x="495" y="20" width="150" height="60" rx="6"/><text class="d-t" x="570.0" y="46.0" text-anchor="middle">F1 test</text><text class="d-s" x="570.0" y="62.0" text-anchor="middle">≥ F1 valid. − 0,05 ?</text><path class="d-line" d="M645,50 L658,50" marker-end="url(#gt-a)"/><path class="d-line" d="M570,80 L570,140" marker-end="url(#gt-a)"/><text class="d-a" x="578" y="115" text-anchor="start">non</text><rect class="d-box accent" x="660" y="20" width="55" height="60" rx="6"/><text class="d-t" x="687.5" y="54.0" text-anchor="middle" style="font-size:12px">oui</text><rect class="d-box ghost" x="155" y="142" width="490" height="56" rx="6"/><text class="d-t" x="400.0" y="166.0" text-anchor="middle">Reste challenger</text><text class="d-s" x="400.0" y="182.0" text-anchor="middle">décision et raison du refus tracées dans MLflow (tag promotion)</text><text class="d-s" x="686" y="104" text-anchor="middle">nouvelle</text><text class="d-s" x="686" y="118" text-anchor="middle">version</text><text class="d-a" x="686" y="132" text-anchor="middle">@champion</text></svg><figcaption>Le troisième test vérifie que le seuil choisi sur la validation tient sur des jours que le modèle n&#x27;a jamais vus.</figcaption></figure>

Le deuxième test réévalue le champion actuel **sur la même validation** que le challenger. Comparer des scores obtenus sur des périodes différentes favoriserait simplement le modèle évalué sur les semaines les plus faciles.

Le champion est désigné par un **alias** dans le registre de modèles (Unity Catalog, via MLflow). Le code de prédiction charge toujours `models:/<nom>@champion` : promouvoir un modèle revient à déplacer l'alias, sans redéploiement. Chaque décision, et la raison d'un refus, est enregistrée comme un tag du run MLflow.

## La boucle complète

<figure class="diagram"><svg viewBox="0 0 728 400" role="img" aria-label="Boucle hebdomadaire d&#x27;entraînement et boucle quotidienne de prédiction" xmlns="http://www.w3.org/2000/svg"><defs><marker id="ml-a" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path class="d-head" d="M0,0 L10,5 L0,10 z"/></marker></defs><text class="d-a" x="20" y="18" text-anchor="start">CHAQUE LUNDI, 05:00</text><rect class="d-box" x="30" y="30" width="130" height="60" rx="6"/><text class="d-t" x="95.0" y="56.0" text-anchor="middle">Dataset figé</text><text class="d-s" x="95.0" y="72.0" text-anchor="middle">version · digest</text><path class="d-line" d="M160,60 L178,60" marker-end="url(#ml-a)"/><rect class="d-box" x="180" y="30" width="130" height="60" rx="6"/><text class="d-t" x="245.0" y="56.0" text-anchor="middle">5 baselines</text><text class="d-s" x="245.0" y="72.0" text-anchor="middle">règles simples</text><path class="d-line" d="M310,60 L328,60" marker-end="url(#ml-a)"/><rect class="d-box" x="330" y="30" width="130" height="60" rx="6"/><text class="d-t" x="395.0" y="56.0" text-anchor="middle">4 modèles</text><text class="d-s" x="395.0" y="72.0" text-anchor="middle">seuil F1</text><path class="d-line" d="M460,60 L478,60" marker-end="url(#ml-a)"/><rect class="d-box" x="480" y="30" width="130" height="60" rx="6"/><text class="d-t" x="545.0" y="56.0" text-anchor="middle">Challenger</text><text class="d-s" x="545.0" y="72.0" text-anchor="middle">meilleur F1</text><path class="d-line" d="M610,60 L628,60" marker-end="url(#ml-a)"/><rect class="d-box accent" x="630" y="30" width="90" height="60" rx="6"/><text class="d-t" x="675.0" y="56.0" text-anchor="middle">Promotion</text><text class="d-s" x="675.0" y="72.0" text-anchor="middle">3 règles</text><path class="d-line" d="M675,90 L675,160" marker-end="url(#ml-a)"/><text class="d-a" x="683" y="130" text-anchor="start">oui</text><rect class="d-box accent" x="480" y="162" width="240" height="56" rx="6"/><text class="d-t" x="600.0" y="186.0" text-anchor="middle">Registre Unity Catalog</text><text class="d-s" x="600.0" y="202.0" text-anchor="middle">alias @champion</text><text class="d-a" x="20" y="270" text-anchor="start">CHAQUE JOUR</text><rect class="d-box" x="30" y="280" width="130" height="60" rx="6"/><text class="d-t" x="95.0" y="306.0" text-anchor="middle">Features du jour</text><text class="d-s" x="95.0" y="322.0" text-anchor="middle">Gold · 04:00</text><path class="d-line" d="M160,310 L178,310" marker-end="url(#ml-a)"/><rect class="d-box" x="180" y="280" width="130" height="60" rx="6"/><text class="d-t" x="245.0" y="306.0" text-anchor="middle">Prédiction</text><text class="d-s" x="245.0" y="322.0" text-anchor="middle">04:30 · champion</text><path class="d-line" d="M310,310 L328,310" marker-end="url(#ml-a)"/><rect class="d-box" x="330" y="280" width="130" height="60" rx="6"/><text class="d-t" x="395.0" y="306.0" text-anchor="middle">Prédictions</text><text class="d-s" x="395.0" y="322.0" text-anchor="middle">Parquet · BigQuery</text><path class="d-line" d="M460,310 L478,310" marker-end="url(#ml-a)"/><rect class="d-box sage" x="480" y="280" width="130" height="60" rx="6"/><text class="d-t" x="545.0" y="306.0" text-anchor="middle">Monitoring</text><text class="d-s" x="545.0" y="322.0" text-anchor="middle">J+1 · Evidently</text><path class="d-line" d="M610,310 L628,310" marker-end="url(#ml-a)"/><rect class="d-box" x="630" y="280" width="90" height="60" rx="6"/><text class="d-t" x="675.0" y="306.0" text-anchor="middle">Discord</text><text class="d-s" x="675.0" y="322.0" text-anchor="middle">alerte</text><path class="d-line" d="M600,218 L600,248 L245,248 L245,278" marker-end="url(#ml-a)"/><text class="d-s" x="420" y="243" text-anchor="middle">charge le modèle @champion</text><path class="d-line" d="M545,340 L545,372 L12,372 L12,60 L28,60" marker-end="url(#ml-a)" stroke-dasharray="4 4"/><text class="d-s" x="300" y="389" text-anchor="middle">jeu d&#x27;entraînement du champion : référence pour mesurer le drift</text></svg><figcaption>Deux boucles indépendantes : l&#x27;entraînement propose un challenger chaque semaine, la prédiction utilise toujours le champion en place.</figcaption></figure>

Chaque jour à 04:30, le champion prédit les trains du jour. Les prédictions sont écrites en Parquet avec la probabilité, la décision et la **version du champion** qui les a produites, puis exposées dans BigQuery pour le tableau de bord.

## Se surveiller le lendemain

Un modèle en production se dégrade sans prévenir : le plan de transport change, une période de travaux commence, les habitudes de retard évoluent. Le lendemain de chaque prédiction, une fois les trains arrivés, [Evidently](https://docs.evidentlyai.com/) produit deux rapports :

- **le drift** : la distribution de chaque feature du jour est comparée à celle du jeu d'entraînement **du champion qui a prédit**, et non à un jeu de référence fixe ;
- **la performance** : précision, rappel et F1 des prédictions de la veille, comparés aux retards réels.

Deux tests déclenchent un message Discord : un F1 du jour inférieur de plus de 0,05 au F1 de test du champion, ou plus de la moitié des features en drift. Le seuil de 0,05 est le même que pour la promotion : un modèle est jugé en production avec la même exigence qu'au moment de sa sélection.

## Ce que je retiens

- **Le cadrage temporel compte plus que l'algorithme.** Une feature qui fuit fausse tous les scores, quel que soit le modèle.
- **Les baselines rendent les scores lisibles.** Elles disent si le modèle apporte vraiment quelque chose.
- **La promotion doit être une règle écrite, pas une décision manuelle.** C'est ce qui permet de réentraîner automatiquement sans craindre une régression.

Prochaine étape : déclencher le réentraînement à partir d'une alerte de drift plutôt que chaque lundi, et suivre les performances par type de train, car un modèle bon en moyenne peut être faible sur les trains les moins fréquents.

Le [dernier article](/articles/serie-sncf-3-infrastructure) décrit l'infrastructure qui fait tourner tout cela, du déploiement à la supervision.

## Sources

- [Code du projet train-flow-analysis](https://github.com/Alcoz/train-flow-analysis), dossier `delay_prediction`
- [MLflow Model Registry et alias de modèles](https://mlflow.org/docs/latest/ml/model-registry/)
- [scikit-learn, FixedThresholdClassifier](https://scikit-learn.org/stable/modules/generated/sklearn.model_selection.FixedThresholdClassifier.html)
- [Documentation Evidently](https://docs.evidentlyai.com/)
