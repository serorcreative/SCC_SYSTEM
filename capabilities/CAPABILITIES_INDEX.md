# SCC — Index des capacités

> Catalogue officiel des **capacités** de Seror Créative Core — ce que SCC sait
> faire, indépendamment de l'implémentation. Réf. chantier :
> `SCC-CORE-CAPABILITIES-001`. Emplacement : `01_CCSC/00_SYSTEM/capabilities/`.
> Version de l'index : 1.0 — 2026-07-06.

Ce catalogue est destiné à être consommé par **BrainAI**, les **Workflows**, les
**Agents** et les **applications** : il expose les services cognitifs de SCC sous
une forme stable et invocable. Chaque capacité possède une fiche autonome
(`SCC-CAP-NNNN`), au format de [`CAPABILITY_TEMPLATE.md`](CAPABILITY_TEMPLATE.md).

**Granularité** : une capacité = un **service réutilisable** (plus fin qu'un
moteur, plus grossier qu'une fonction). **Statut** : `Disponible` (exercée en V1),
`Latente` (contrat présent en Fondation, non encore branché aux moteurs).

---

## Classification par familles (orientée BrainAI)

Les capacités sont classées par **fonction cognitive**, pour préparer BrainAI à
raisonner sur ce que SCC sait faire, au-delà du découpage en moteurs.

| Famille | Fonction cognitive | Porteur principal |
|--------|--------------------|-------------------|
| **A — Acquisition & Perception** | percevoir, capter, fiabiliser les sources | INGESTION |
| **B — Structuration cognitive** | découper, typer, scorer, dédupliquer | INGESTION / EXTRACTION |
| **C — Mémoire & Persistance** | mémoriser, historiser, valider, retrouver | MEMORY |
| **D — Connaissance & Sémantique** | consolider, organiser, relier | KNOWLEDGE |
| **E — Raisonnement & Inférence** | inférer, répondre, analyser, prioriser | REASONING |
| **F — Orchestration & Exécution** | enchaîner, exécuter, isoler | ORCHESTRATOR |
| **G — Fondation & Contrats** | contrats universels, primitives partagées | FOUNDATION |
| **H — Assurance & Gouvernance** | garantir, tracer, vérifier, rendre compte, gouverner | transverse |

---

## Répertoire complet

### A — Acquisition & Perception
| ID | Capacité | Statut |
|----|----------|--------|
| [SCC-CAP-0001](SCC-CAP-0001-ingestion-multi-sources.md) | Ingestion multi-sources | Disponible |
| [SCC-CAP-0002](SCC-CAP-0002-controle-integrite.md) | Contrôle d'intégrité | Disponible |
| [SCC-CAP-0003](SCC-CAP-0003-copie-raw-archivage.md) | Copie RAW immuable & archivage | Disponible |
| [SCC-CAP-0004](SCC-CAP-0004-decompression-archives.md) | Décompression d'archives | Disponible |
| [SCC-CAP-0005](SCC-CAP-0005-inventaire-source.md) | Inventaire de source | Disponible |
| [SCC-CAP-0006](SCC-CAP-0006-extraction-contenu.md) | Extraction de contenu | Disponible |
| [SCC-CAP-0007](SCC-CAP-0007-normalisation-texte.md) | Normalisation de texte | Disponible |
| [SCC-CAP-0008](SCC-CAP-0008-surveillance-source.md) | Surveillance de source | Disponible |

### B — Structuration cognitive
| ID | Capacité | Statut |
|----|----------|--------|
| [SCC-CAP-0009](SCC-CAP-0009-decoupage-fragments.md) | Découpage en fragments | Disponible |
| [SCC-CAP-0010](SCC-CAP-0010-classification-marqueurs.md) | Classification par marqueurs | Disponible |
| [SCC-CAP-0011](SCC-CAP-0011-creation-objets-cognitifs.md) | Création d'objets cognitifs | Disponible |
| [SCC-CAP-0012](SCC-CAP-0012-extraction-elements-typees.md) | Extraction d'éléments cognitifs typés | Disponible |
| [SCC-CAP-0013](SCC-CAP-0013-scoring-confiance.md) | Scoring de confiance | Disponible |
| [SCC-CAP-0014](SCC-CAP-0014-deduplication.md) | Déduplication | Disponible |

### C — Mémoire & Persistance
| ID | Capacité | Statut |
|----|----------|--------|
| [SCC-CAP-0015](SCC-CAP-0015-memorisation.md) | Mémorisation | Disponible |
| [SCC-CAP-0016](SCC-CAP-0016-fusion-cognitive.md) | Fusion cognitive | Disponible |
| [SCC-CAP-0017](SCC-CAP-0017-versionnement.md) | Versionnement | Disponible |
| [SCC-CAP-0018](SCC-CAP-0018-historisation.md) | Historisation | Disponible |
| [SCC-CAP-0019](SCC-CAP-0019-tracabilite-provenance.md) | Traçabilité de provenance | Disponible |
| [SCC-CAP-0020](SCC-CAP-0020-validation-cycle-de-vie.md) | Validation (cycle de vie) | Disponible |
| [SCC-CAP-0021](SCC-CAP-0021-liaison-objets.md) | Liaison d'objets | Disponible |
| [SCC-CAP-0022](SCC-CAP-0022-recherche-memoire.md) | Recherche en mémoire | Disponible |

### D — Connaissance & Sémantique
| ID | Capacité | Statut |
|----|----------|--------|
| [SCC-CAP-0023](SCC-CAP-0023-promotion-connaissance.md) | Promotion en connaissance | Disponible |
| [SCC-CAP-0024](SCC-CAP-0024-taxonomie.md) | Taxonomie | Disponible |
| [SCC-CAP-0025](SCC-CAP-0025-canonisation.md) | Canonisation | Disponible |
| [SCC-CAP-0026](SCC-CAP-0026-structuration-relations.md) | Structuration des relations | Disponible |
| [SCC-CAP-0027](SCC-CAP-0027-vue-semantique.md) | Vue sémantique (graphe) | Disponible |
| [SCC-CAP-0028](SCC-CAP-0028-controle-coherence.md) | Contrôle de cohérence | Disponible |
| [SCC-CAP-0029](SCC-CAP-0029-recherche-connaissance.md) | Recherche de connaissance | Disponible |

### E — Raisonnement & Inférence
| ID | Capacité | Statut |
|----|----------|--------|
| [SCC-CAP-0030](SCC-CAP-0030-traversee-graphe.md) | Traversée de graphe | Disponible |
| [SCC-CAP-0031](SCC-CAP-0031-inference-symbolique.md) | Inférence symbolique | Disponible |
| [SCC-CAP-0032](SCC-CAP-0032-reponses-ancrees.md) | Réponses ancrées | Disponible |
| [SCC-CAP-0033](SCC-CAP-0033-assemblage-contexte.md) | Assemblage de contexte | Disponible |
| [SCC-CAP-0034](SCC-CAP-0034-chaines-raisonnement.md) | Chaînes de raisonnement | Disponible |
| [SCC-CAP-0035](SCC-CAP-0035-detection-lacunes.md) | Détection de lacunes | Disponible |
| [SCC-CAP-0036](SCC-CAP-0036-detection-contradictions.md) | Détection de contradictions | Disponible |
| [SCC-CAP-0037](SCC-CAP-0037-priorisation.md) | Priorisation | Disponible |

### F — Orchestration & Exécution
| ID | Capacité | Statut |
|----|----------|--------|
| [SCC-CAP-0038](SCC-CAP-0038-orchestration-bout-en-bout.md) | Orchestration de bout en bout | Disponible |
| [SCC-CAP-0039](SCC-CAP-0039-bootstrap-dynamique.md) | Bootstrap dynamique de composants | Disponible |
| [SCC-CAP-0040](SCC-CAP-0040-generation-fixtures.md) | Génération de fixtures de démonstration | Disponible |

### G — Fondation & Contrats
| ID | Capacité | Statut |
|----|----------|--------|
| [SCC-CAP-0041](SCC-CAP-0041-objet-cognitif-universel.md) | Objet cognitif universel | Latente |
| [SCC-CAP-0042](SCC-CAP-0042-identite-universelle.md) | Identité universelle | Latente |
| [SCC-CAP-0043](SCC-CAP-0043-modele-tracabilite-universel.md) | Modèle de traçabilité universel | Latente |
| [SCC-CAP-0044](SCC-CAP-0044-cycle-de-vie-statuts.md) | Cycle de vie & statuts | Latente |
| [SCC-CAP-0045](SCC-CAP-0045-primitives-deterministes.md) | Primitives déterministes | Latente |
| [SCC-CAP-0046](SCC-CAP-0046-serialisation-compatibilite.md) | Sérialisation & compatibilité de schéma | Latente |
| [SCC-CAP-0047](SCC-CAP-0047-extensibilite-interfaces.md) | Extensibilité & interfaces de migration | Latente |
| [SCC-CAP-0048](SCC-CAP-0048-evenements-jobs.md) | Événements & jobs | Latente |

### H — Assurance & Gouvernance
| ID | Capacité | Statut |
|----|----------|--------|
| [SCC-CAP-0049](SCC-CAP-0049-contrats-donnees.md) | Contrats de données inter-modules | Disponible |
| [SCC-CAP-0050](SCC-CAP-0050-tracabilite-bout-en-bout.md) | Traçabilité de bout en bout | Disponible |
| [SCC-CAP-0051](SCC-CAP-0051-verification-integrite.md) | Vérification d'intégrité | Disponible |
| [SCC-CAP-0052](SCC-CAP-0052-reporting-normalise.md) | Reporting normalisé | Disponible |
| [SCC-CAP-0053](SCC-CAP-0053-gouvernance-doctrines.md) | Gouvernance & doctrines | Disponible |

**Total : 53 capacités** — 45 `Disponible`, 8 `Latente` (Fondation, en attente
d'adoption par migration).

---

## Répartition

| Famille | Nombre |
|--------|--------|
| A — Acquisition & Perception | 8 |
| B — Structuration cognitive | 6 |
| C — Mémoire & Persistance | 8 |
| D — Connaissance & Sémantique | 7 |
| E — Raisonnement & Inférence | 8 |
| F — Orchestration & Exécution | 3 |
| G — Fondation & Contrats | 8 |
| H — Assurance & Gouvernance | 5 |

## Gouvernance du catalogue

- Une capacité reçoit le **prochain identifiant libre** (`SCC-CAP-0054`, …) ;
  un numéro n'est jamais réattribué.
- Une capacité **décrit un service**, pas une implémentation : elle survit aux
  refontes internes.
- L'ajout d'une capacité structurante ou le changement d'une famille est tracé par
  un **ADR** ([`../SCC_DECISION_RECORD.md`](../SCC_DECISION_RECORD.md)).
- Ce catalogue respecte les doctrines, en premier lieu [[SCC-DOC-0002]] (contrats),
  [[SCC-DOC-0016]] (traçabilité) et [[SCC-DOC-0029]] (intelligence branchable).
