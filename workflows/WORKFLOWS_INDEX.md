# SCC — Index des workflows

> Catalogue officiel des **workflows** de Seror Créative Core — **COMMENT plusieurs
> Skills s'enchaînent** pour réaliser un objectif métier. Réf. chantier :
> `SCC-CORE-WORKFLOWS-001`. Emplacement : `01_CCSC/00_SYSTEM/workflows/`.
> Version de l'index : 1.0 — 2026-07-06.

**Hiérarchie SCC.** Capacité (QUOI) ▸ Skill (COMMENT une capacité) ▸ **Workflow**
(COMMENT des Skills s'enchaînent pour un but). Un Workflow est une **procédure
officielle** — un **plan d'exécution**, pas du code. Les Workflows sont les plans
que **BrainAI** exécutera, en composant des [Skills](../skills/) qui mobilisent des
[capacités](../capabilities/).

Chaque Workflow possède une fiche autonome (`SCC-WF-NNNN`), au format de
[`WORKFLOW_TEMPLATE.md`](WORKFLOW_TEMPLATE.md), avec **étapes détaillées**, **points
de contrôle** (dont validations humaines) et **exceptions**.

---

## Classification par familles (domaines métier — exécution BrainAI)

| Famille | Domaine | Finalité |
|--------|---------|----------|
| **A — Cognition & Exploitation** | faire tourner le cerveau | ingérer, savoir, répondre, auditer |
| **B — Construction & Livraison** | bâtir et livrer des composants | créer, publier, faire évoluer |
| **C — Gouvernance & Décision** | encadrer et documenter | chantiers, doctrines, catalogues, ADR |
| **D — Qualité & Release** | garantir et versionner | valider, releaser, corriger, déprécier |

**Maturité** : `Établi` (déjà exécuté) · `Défini` (prêt, non exécuté) · `Planifié`.

---

## Répertoire complet

### A — Cognition & Exploitation
| ID | Workflow | Maturité |
|----|----------|----------|
| [SCC-WF-0001](SCC-WF-0001-orchestration-complete.md) | Orchestration complète SCC | Établi |
| [SCC-WF-0002](SCC-WF-0002-repondre-question-citee.md) | Répondre à une question avec citations | Établi |
| [SCC-WF-0003](SCC-WF-0003-auditer-le-savoir.md) | Auditer le savoir | Établi |

### B — Construction & Livraison
| ID | Workflow | Maturité |
|----|----------|----------|
| [SCC-WF-0004](SCC-WF-0004-creation-moteur-scc.md) | Création d'un moteur SCC | Établi |
| [SCC-WF-0005](SCC-WF-0005-publication-module.md) | Publication d'un module | Établi |
| [SCC-WF-0006](SCC-WF-0006-evolution-module.md) | Évolution d'un module | Défini |
| [SCC-WF-0007](SCC-WF-0007-onboarder-nouvelle-source.md) | Onboarder une nouvelle source | Défini |
| [SCC-WF-0008](SCC-WF-0008-migration-vers-fondation.md) | Migration progressive vers la Fondation | Planifié |

### C — Gouvernance & Décision
| ID | Workflow | Maturité |
|----|----------|----------|
| [SCC-WF-0009](SCC-WF-0009-creation-chantier-documentaire.md) | Création d'un chantier documentaire | Établi |
| [SCC-WF-0010](SCC-WF-0010-revue-architecture.md) | Revue d'architecture | Établi |
| [SCC-WF-0011](SCC-WF-0011-creation-doctrine.md) | Création d'une doctrine | Établi |
| [SCC-WF-0012](SCC-WF-0012-creation-capability.md) | Création d'une Capability | Établi |
| [SCC-WF-0013](SCC-WF-0013-creation-skill.md) | Création d'un Skill | Établi |
| [SCC-WF-0014](SCC-WF-0014-creation-workflow.md) | Création d'un Workflow | Établi |
| [SCC-WF-0015](SCC-WF-0015-creation-adr.md) | Création d'un ADR | Défini |

### D — Qualité & Release
| ID | Workflow | Maturité |
|----|----------|----------|
| [SCC-WF-0016](SCC-WF-0016-validation-qualite.md) | Validation qualité | Établi |
| [SCC-WF-0017](SCC-WF-0017-cycle-de-release.md) | Cycle de release | Établi |
| [SCC-WF-0018](SCC-WF-0018-preparation-version-majeure.md) | Préparation d'une version majeure | Planifié |
| [SCC-WF-0019](SCC-WF-0019-traitement-bug-critique.md) | Traitement d'un bug critique | Défini |
| [SCC-WF-0020](SCC-WF-0020-depreciation-element.md) | Dépréciation d'un élément | Défini |

**Total : 20 Workflows** — 13 `Établi`, 5 `Défini`, 2 `Planifié`.

---

## Répartition

| Famille | Nombre |
|--------|--------|
| A — Cognition & Exploitation | 3 |
| B — Construction & Livraison | 5 |
| C — Gouvernance & Décision | 7 |
| D — Qualité & Release | 5 |

## Préparation à BrainAI

Chaque Workflow est décrit comme un **plan exécutable** : un déclencheur, des
préconditions, une séquence d'étapes (chacune = un Skill ou une décision), des
**points de contrôle** et des **exceptions**. BrainAI exécutera un Workflow en
invoquant ses Skills dans l'ordre, en respectant les points de contrôle — dont les
**validations humaines obligatoires** (push, passage public, version majeure,
modification d'un moteur gelé), qui ne sont **jamais** automatisées.

Les Workflows sont **agnostiques de l'exécuteur** : humain, orchestrateur, Agent ou
BrainAI suivent le même plan.

## Gouvernance du catalogue

- Un Workflow reçoit le **prochain identifiant libre** ; un numéro n'est jamais
  réattribué.
- Un Workflow **décrit un plan**, pas une implémentation : il survit aux refontes.
- L'ajout d'un Workflow structurant est tracé par un **ADR**
  ([`../SCC_DECISION_RECORD.md`](../SCC_DECISION_RECORD.md)).
- Respecte les doctrines, en premier lieu [[SCC-DOC-0004]] (méthode avant
  exécution), [[SCC-DOC-0016]] (traçabilité) et [[SCC-DOC-0015]] (gouvernance avant
  extension).
