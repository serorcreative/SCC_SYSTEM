# SCC — Rapport de construction du graphe (V1)

> Chantier : `SCC-GRAPH-001`. Emplacement : `01_CCSC/00_SYSTEM/graph/`.
> Version : 1.0 — 2026-07-06. Architecte principal SCC.
> Prérequis traité : **R-01** (matérialiser le méta-modèle en graphe interrogeable).

Ce rapport rend compte de la **matérialisation officielle du graphe SCC**, dérivé
des catalogues existants sans invention de concept. Modèle :
[`SCC_GRAPH_MODEL.md`](SCC_GRAPH_MODEL.md) · Schéma :
[`SCC_GRAPH_SCHEMA.md`](SCC_GRAPH_SCHEMA.md).

## 1. Documents et artefacts créés

| Artefact | Rôle |
|----------|------|
| `SCC_GRAPH_MODEL.md` | Modèle conceptuel du graphe (nœuds, relations, dérivation, interrogation). |
| `SCC_GRAPH_SCHEMA.md` | Schéma des données (champs des nœuds/arêtes/index, conventions d'id). |
| `SCC_GRAPH_NODES.jsonl` | **197** nœuds (un par ligne). |
| `SCC_GRAPH_EDGES.jsonl` | **930** arêtes dirigées typées (une par ligne). |
| `SCC_GRAPH_INDEX.json` | Résumé, histogrammes, adjacence, anomalies. |
| `SCC_GRAPH_REPORT.md` | Ce rapport. |

## 2. Nœuds — **197**

| Type de nœud | Entité méta-modèle | Nombre |
|--------------|--------------------|-------:|
| Capability | Capability (2) | 53 |
| Skill | Skill (3) | 42 |
| Doctrine | Doctrine (1) | 30 |
| Agent | Agent (5) | 20 |
| Workflow | Workflow (4) | 20 |
| Document *(source)* | — (structurel) | 10 |
| ADR | ADR (6) | 8 |
| Contract | Contract (12) | 6 |
| Engine | Engine (8) | 5 |
| Module | Module (7) | 2 |
| Runtime | Runtime (10) | 1 |
| **Total** | | **197** |

Couverture par catalogue : doctrines 30 · capabilities 53 · skills 42 · workflows
20 · agents 20 · decisions (ADR) 8 · moteurs 5 · contrats 6 · fondation 1 ·
orchestrateur 1 · runtime 1 · meta_model 5 · readiness 5. *(Fichiers d'index et de
template exclus : ce ne sont pas des entités.)*

## 3. Relations — **930**

| Relation | Nombre | Nature |
|----------|-------:|--------|
| `governs` | 364 | gouvernance (Doctrine → entité) |
| `uses` | 294 | usage (Skill→Capability, Agent/Workflow→Skill…) |
| `references` | 148 | liens souples (ADR→Doctrine, Doctrine→Doctrine) |
| `orchestrates` | 60 | orchestration (Agent→Workflow, Runtime→Engine) |
| `implements` | 46 | réalisation (Engine→Capability, Module→Contract) |
| `consumes` | 5 | flux d'entrée (Engine→Contract) |
| `produces` | 5 | flux de sortie (Engine→Contract) |
| `depends_on` | 5 | dépendance (Engine→Contract SccObject) |
| `extends` | 3 | composition (Skill→Skill) |
| **Total** | **930** | 9 des 16 relations officielles |

Origine des arêtes : **863 documentaires** (dérivées des liens `[[…]]` des
catalogues) · **67 structurelles** (squelette d'architecture : flux cognitif,
orchestration, rattachement moteur↔capacité).

### Lecture des axes demandés

- **Sources documentaires** : chaque nœud porte son `source` ; chaque arête sa
  `provenance`.
- **Liens inter-catalogues** : Skill→Capability, Workflow→Skill, Agent→Skill/
  Workflow, ADR→Doctrine, Engine→Capability… tous matérialisés et typés.
- **Dépendances** : flux cognitif `Engine —produces/consumes→ Contract` et
  `Engine —depends_on→ CONTRACT:scc_object` ; `Runtime —uses→ Module`.
- **Gouvernances** : **364** arêtes `governs` (les 30 doctrines gouvernent
  effectivement au moins un nœud — **30/30 actives**).
- **Traçabilités** : `references` (148) + `provenance` de chaque arête ; épine
  dorsale [[SCC-DOC-0016]].

## 4. Intégrité — couverture

| Contrôle | Résultat |
|----------|----------|
| Doctrines gouvernant ≥ 1 nœud | **30 / 30** ✅ |
| Skills mobilisant ≥ 1 capability | **42 / 42** ✅ |
| Workflows mobilisant ≥ 1 skill/capability | **20 / 20** ✅ |
| Agents avec ≥ 1 relation sortante | **19 / 20** ⚠️ |
| Capabilities rattachées à un moteur (`implements`) | **38 / 53** (15 transverses) |
| Arêtes conformes à la grammaire | **930 / 930** ✅ |
| Cibles de lien manquantes (dangling) | **0** ✅ |

## 5. Orphelins — **4** (tous documentaires, bénins)

Nœuds de degré total nul :

- `meta_model:ENTITIES.md`, `meta_model:META_MODEL_EXAMPLES.md`
- `readiness:SCC_DEPENDENCY_MATRIX.md`, `readiness:SCC_READINESS_REPORT.md`

Ce sont des **documents de spécification/rapport** de type `Document`. Ils sont
référencés dans l'écosystème par des **liens de chemin Markdown** (`[...](…)`), et
non par des wikilinks `[[…]]` — hors du périmètre de dérivation V1. **Aucun orphelin
parmi les entités du monde** (doctrines, capabilities, skills, workflows, agents,
ADR, moteurs) : l'intégrité fonctionnelle est intacte.

## 6. Conflits / relations invalides — **0**

- **Relations hors grammaire** : **0**. Toutes les arêtes respectent la grammaire
  des triplets du méta-modèle.
- **Cibles absentes** : **0**. Chaque lien `[[…]]` pointe vers un nœud existant.

Deux anomalies détectées à la première passe ont été **corrigées à la source de
dérivation** (et non masquées) :

1. trois `Skill —uses→ Skill` requalifiés en `extends` (composition de skills,
   grammaire `Skill extends Skill`) ;
2. un faux positif `Workflow —references→ Workflow` issu d'un gras d'emphase pris
   pour une étiquette de champ — corrigé en n'acceptant une étiquette qu'en **début
   de ligne**.

Après correction : **931 → 930 arêtes, 0 invalide**.

## 7. Points d'attention (non bloquants)

- **`SCC-AGENT-0020` — Superviseur (BrainAI)** : 0 relation **sortante** (il est
  *incarné par* BrainAI et **gouverne/valide**, d'où des liens surtout entrants).
  Non orphelin (degré entrant > 0). Cohérent avec son rôle supervisant.
- **15 capabilities sans moteur** (`SCC-CAP-0038…0053`) : capacités **transverses**
  (orchestration, primitives de fondation, gouvernance) qui ne relèvent d'aucun
  moteur cognitif — absence d'arête `Engine —implements→` **attendue et correcte**.
  Elles restent connectées (utilisées par skills/agents).
- **Documents orphelins** (§5) : lien par chemin, hors dérivation wikilink V1.

Aucun de ces points ne traduit une incohérence : ce sont des **caractéristiques**
du corpus, correctement révélées par le graphe.

## 8. Conformité aux contraintes

| Contrainte | Statut |
|------------|--------|
| Aucun moteur modifié | ✅ (lecture seule des catalogues) |
| Aucun dépôt Git / commit / push | ✅ |
| Aucune migration | ✅ |
| Aucune donnée RAW | ✅ (spécifications/catalogues uniquement) |
| Aucun export OpenAI touché | ✅ |
| Pas de base externe / Neo4j / RDF / réseau | ✅ (JSON/JSONL local) |
| JSON/JSONL uniquement (V1) | ✅ |

## 9. Verdict sur R-01

> ## ✅ R-01 LEVÉ
>
> Le méta-modèle SCC, jusqu'ici **conceptuel**, est désormais **matérialisé en
> graphe interrogeable** : **197 nœuds** typés selon les 15 entités officielles,
> **930 relations** dirigées conformes à la grammaire (**0 invalide, 0 cible
> manquante**), avec **provenance** sur chaque arête. Le graphe est déterministe,
> sérialisé en JSON/JSONL, navigable sans base ni réseau, et dérivé **sans inventer
> aucun concept**. Les deux prérequis de la revue de préparation sont maintenant
> traités : **R-02** (registre ADR) et **R-01** (graphe).

Les recommandations parallélisables restent ouvertes (R-03 `schema_version`, R-04
expansion des références « par plage » — qui réduirait encore les liens implicites),
sans bloquer l'exploitation du graphe.

## Références

- Décision cadre : [`../decisions/ADR-0006-meta-model-officiel.md`](../decisions/ADR-0006-meta-model-officiel.md),
  [`../decisions/ADR-0007-readiness-et-criteres-brainai.md`](../decisions/ADR-0007-readiness-et-criteres-brainai.md).
- Revue : [`../readiness/SCC_READINESS_REPORT.md`](../readiness/SCC_READINESS_REPORT.md) (R-01).
- Méta-modèle : [`../meta_model/META_MODEL.md`](../meta_model/META_MODEL.md).
- Doctrines : [[SCC-DOC-0016]] Traçabilité complète · [[SCC-DOC-0004]] Architecture
  avant implémentation.
