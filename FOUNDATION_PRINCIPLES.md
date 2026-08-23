# SCC — Principes immuables de la fondation (la Constitution)

> Document de gouvernance de **Seror Créative Core**.
> Réf. chantier : `SCC-CORE-FOUNDATION-001`. Emplacement : `01_CCSC/00_SYSTEM/`.
> Établi le 2026-07-06.

Ce document énonce les **principes immuables** qui régissent `SCC_FOUNDATION` et
son usage par l'ensemble de l'écosystème Seror Créative (et, à terme, BrainAI).
Ces principes sont **contraignants** : tout chantier futur doit s'y conformer.
Ils ne changent que par une décision d'architecture explicite, documentée et
datée. On ne les contourne pas « pour aller plus vite ».

---

## Article 1 — La fondation ne dépend d'aucun moteur

`SCC_FOUNDATION` n'importe, ne référence et ne connaît **aucun** moteur
(INGESTION, EXTRACTION, MEMORY, KNOWLEDGE, REASONING, ORCHESTRATOR). Elle est le
**socle**, jamais le sommet. Toute dépendance d'un moteur vers la fondation est
autorisée ; l'inverse est **interdit**. Cette asymétrie garantit qu'aucune
évolution d'un moteur ne peut casser la fondation.

## Article 2 — Les moteurs peuvent dépendre de la fondation

Un moteur **peut** adopter la fondation, en tout ou partie, quand un chantier
dédié le décide. Cette adoption est un **choix**, jamais une contrainte imposée
d'en haut : un moteur non migré reste pleinement valide. La fondation offre un
langage ; elle ne l'impose pas.

## Article 3 — Les contrats sont immuables

Un contrat publié (champ, format, sémantique d'un objet fondamental) **ne change
jamais de signification**. Ce qui est écrit dans un `to_dict` d'une version de
schéma donnée reste vrai pour toujours à cette version. La stabilité prime :
d'autres composants et d'autres années en dépendent.

## Article 4 — Les évolutions sont additives

On fait évoluer la fondation en **ajoutant** (nouveau champ optionnel, nouvelle
valeur d'énumération, nouvel objet), jamais en retirant ni en renommant au sein
d'un même majeur. Tout ajout porte une valeur par défaut tolérante. « Ajouter,
ne pas retirer » est la règle par défaut.

## Article 5 — Les Protocols sont préférés à l'héritage

La conformité à la fondation se prouve par **typage structurel** (`typing.Protocol`),
pas par héritage. Un composant est conforme parce qu'il **expose** les bonnes
méthodes, non parce qu'il hérite d'une classe. Cela permet une adoption
progressive, sans couplage rigide ni hiérarchie fragile.

## Article 6 — La compatibilité prime sur la réécriture

Devant un choix entre « réécrire proprement » et « rester compatible », la
**compatibilité gagne**. Les migrations se font par petits pas rétrocompatibles,
jamais par rupture brutale. Un moteur validé n'est jamais réécrit d'un bloc. Le
pont `SccObject.from_legacy` incarne ce principe : on absorbe l'existant, on ne
le détruit pas.

## Article 7 — La traçabilité est obligatoire

Tout objet porte son identité, sa provenance, sa version et son empreinte. Toute
conclusion (inférence, réponse) cite ses sources. **Rien n'est affirmé sans être
remontable à son origine.** La provenance et l'historique sont **append-only** :
on enrichit, on ne réécrit pas le passé.

## Article 8 — Les conventions sont exécutables

Une convention qui ne peut être **vérifiée par un test** n'est qu'un vœu. Les
conventions de SCC (nommage, identifiants, versions, timestamps, confiance,
relations, statuts, rapports, erreurs, compatibilité) sont donc rendues
exécutables (`conventions.py`) et couvertes par des tests. Le langage se défend
lui-même.

## Article 9 — Toute évolution majeure implique une nouvelle version de schéma

Un changement **rupteur** (suppression/renommage de champ, changement de
sémantique) exige d'incrémenter le **majeur** de `SCHEMA_VERSION` — jamais en
silence. Les majeurs doivent être égaux pour que deux composants échangent ; une
rupture est donc toujours **explicite, planifiée et détectable**.

---

## Portée et application

- Ces principes s'appliquent à `SCC_FOUNDATION` et à tout composant qui l'adopte.
- Un moteur non migré n'y est pas soumis, mais **le deviendra** lors de sa
  migration.
- En cas de conflit entre rapidité et principe, **le principe l'emporte** : la
  fondation est un investissement de long terme, pas une commodité de court terme.

## Révision

Ces principes sont **immuables par défaut**. Leur révision est une **décision
d'architecture** : elle requiert une justification écrite, une date, et la mise à
jour conjointe de `SCC_ARCHITECTURE_MAP.md`. Aucune révision informelle n'est
valide.

---

*« Si je devais reconstruire SCC dans cinq ans, ces neuf articles sont ce que
j'aurais aimé trouver écrits, respectés et testés. »*
