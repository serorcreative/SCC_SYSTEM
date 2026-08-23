# SCC — Propositions de refactoring futur

> Registre des améliorations identifiées **sans jamais modifier** les moteurs
> validés. Chaque proposition attend un chantier dédié et sa propre validation.
> Aucune idée ne doit être perdue.

Origine : chantier `SCC-CORE-FOUNDATION-001` (construction de `SCC_FOUNDATION`).
Date : 2026-07-06.

---

## RF-001 — Mutualiser `Report`/`Check` via la fondation

- **Module concerné** : les cinq moteurs + l'orchestrateur.
- **Description** : chaque moteur embarque une copie quasi identique de
  `Report`/`Check`. Les remplacer par `scc_foundation.report`.
- **Raison** : duplication de code, risque de divergence silencieuse.
- **Bénéfices attendus** : source unique, sévérités (`info`/`warning`/`error`)
  gratuites, rapports homogènes dans tout l'écosystème.
- **Priorité** : haute (remplacement *drop-in*, faible risque).
- **Impacts éventuels** : quasi nuls (mêmes champs `label`/`passed`/`detail`) ;
  vérifier les tests qui inspectent la structure du rapport.

## RF-002 — Mutualiser l'horloge injectable

- **Module concerné** : MEMORY, KNOWLEDGE, REASONING (et futurs modules).
- **Description** : `SystemClock`/`FixedClock` sont redéfinis dans plusieurs
  moteurs ; adopter `scc_foundation.timeutil`.
- **Raison** : duplication ; garantir une convention de temps unique (UTC ISO-8601).
- **Bénéfices attendus** : temporalité cohérente, tests déterministes partagés.
- **Priorité** : haute (drop-in).
- **Impacts éventuels** : nuls si l'API `now()` est conservée.

## RF-003 — Unifier la génération d'identifiants

- **Module concerné** : tous les moteurs (`new_id`).
- **Description** : remplacer les `new_id` locaux par `scc_foundation.identifier`
  (avec `SequentialFactory` pour les tests).
- **Raison** : convention d'identifiant unique et validable.
- **Bénéfices attendus** : identifiants vérifiables (`is_valid_identifier`),
  fabrique déterministe pour les tests.
- **Priorité** : moyenne.
- **Impacts éventuels** : les anciens identifiants restent valides (même format).

## RF-004 — Standardiser l'empreinte de contenu (SHA-1 → SHA-256)

- **Module concerné** : MEMORY, KNOWLEDGE, EXTRACTION (dedup_key/checksum).
- **Description** : les moteurs utilisent SHA-1 ; la fondation standardise SHA-256
  (`scc_foundation.hashing`).
- **Raison** : robustesse cryptographique et cohérence.
- **Bénéfices attendus** : empreintes homogènes, meilleure résistance aux collisions.
- **Priorité** : moyenne.
- **Impacts éventuels** : **rupteur pour les données existantes** — les empreintes
  et clés de déduplication changent ; prévoir une **réindexation** lors de la
  migration. À planifier explicitement.

## RF-005 — Unifier provenance et relations

- **Module concerné** : MEMORY (`ProvenanceEntry`/`Link`), KNOWLEDGE (`SourceRef`/
  `Relation`), REASONING (`Edge`).
- **Description** : converger vers `scc_foundation.provenance` et
  `scc_foundation.relation` (avec alias `from_dict` déjà prévus).
- **Raison** : trois modèles proches mais divergents pour les mêmes concepts.
- **Bénéfices attendus** : lignage inter-modules homogène, relations à propriétés
  centralisées (symétrie/transitivité/inverse).
- **Priorité** : moyenne.
- **Impacts éventuels** : mapping de champs ; les alias de la fondation limitent le
  risque. Vérifier la sérialisation des liens.

## RF-006 — Valider les transitions de statut

- **Module concerné** : MEMORY (et KNOWLEDGE).
- **Description** : MEMORY autorise aujourd'hui n'importe quel `set_status` ;
  adopter `scc_foundation.status` (transitions vérifiées).
- **Raison** : éviter des transitions incohérentes (ex. archivé → candidat direct).
- **Bénéfices attendus** : cycle de vie discipliné et auditable.
- **Priorité** : basse (à valider fonctionnellement d'abord).
- **Impacts éventuels** : certains flux existants pourraient devenir invalides ;
  soit les corriger, soit étendre le cycle de vie via le registre.

## RF-007 — Adopter `SccObject` comme contrat d'échange

- **Module concerné** : tous, aux frontières d'échange.
- **Description** : produire/consommer `SccObject` (via `from_legacy`/`to_dict`)
  aux entrées-sorties, puis en interne quand c'est stabilisé.
- **Raison** : un contrat pivot unique simplifie durablement l'écosystème.
- **Bénéfices attendus** : interopérabilité maximale, `schema_version` de bout en
  bout, base commune pour BrainAI.
- **Priorité** : stratégique (long terme, après RF-001..005).
- **Impacts éventuels** : chantier substantiel par moteur ; à mener par étapes
  rétrocompatibles (voir `foundation/docs/MIGRATION.md`).

## RF-008 — Orchestrateur : jobs et événements

- **Module concerné** : ORCHESTRATOR (et watchers futurs de l'INGESTION).
- **Description** : modéliser les étapes d'orchestration en `SCC_JOB` et journaliser
  en `SCC_EVENT`.
- **Raison** : préparer l'automatisation (files, reprises, planification).
- **Bénéfices attendus** : ordonnancement traçable, reprises sur échec,
  parallélisation future.
- **Priorité** : basse (dépend de l'ouverture du chantier automatisation).
- **Impacts éventuels** : nouveaux artefacts runtime ; aucun impact sur les moteurs.

## RF-009 — Validation mémoire non-humaine dans l'orchestrateur (dette de démo)

- **Module concerné** : ORCHESTRATOR.
- **Description** : la démo valide automatiquement les objets mémoire pour
  alimenter KNOWLEDGE. En production, la validation est un acte humain (ou une
  politique explicite).
- **Raison** : distinguer clairement démonstration et exploitation réelle.
- **Bénéfices attendus** : éviter qu'une auto-validation de démo se glisse en
  production.
- **Priorité** : moyenne (à traiter quand une exploitation réelle sera branchée).
- **Impacts éventuels** : nécessite une politique de validation configurable ou une
  étape humaine ; documenté dans le README de l'orchestrateur.
