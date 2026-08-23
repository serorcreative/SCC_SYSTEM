# SCC — Carte officielle du cerveau

> **Seror Créative Core (SCC)** — document de référence central.
> Réf. chantier initial : `SCC-CORE-DOC-001`. Emplacement : `01_CCSC/00_SYSTEM/`.
> Dernière mise à jour : 2026-07-06 — intègre `SCC_ORCHESTRATOR` et
> `SCC_FOUNDATION` (chantier `SCC-CORE-FOUNDATION-001`).

Ce document est la **carte du cerveau SCC** : il permet de reprendre le projet
rapidement, sans relire le code. Il décrit la vision, le flux officiel, le rôle
de chaque moteur, leurs contrats de données, leurs dépôts, et l'état d'avancement.

---

## 1. Vision générale

SCC transforme des **sources hétérogènes** (exports IA, documents, code, médias…)
en **connaissance exploitable et raisonnée**, à travers une chaîne de moteurs
**indépendants**, reliés **uniquement par contrat de données**.

Principes fondateurs :

- **Un moteur = une responsabilité.** Chaque étage fait une seule chose, bien.
- **Couplage faible.** Les moteurs ne s'importent jamais entre eux ; ils
  échangent des **fichiers au format stable** (JSON / JSONL).
- **Sans dépendance externe.** Chaque moteur V1 repose sur la bibliothèque
  standard Python. Les briques lourdes (OCR, LLM, embeddings) se branchent
  derrière des interfaces, sans alourdir le socle.
- **Traçabilité de bout en bout.** Empreintes, provenance, versions, citations :
  rien n'est affirmé sans être remontable à sa source.
- **Déterminisme.** Mêmes entrées → mêmes sorties (indispensable aux tests et à
  la confiance).
- **Langage universel (fondation).** `SCC_FOUNDATION` définit les contrats
  fondamentaux communs (objets, conventions, interfaces). Les moteurs actuels
  n'en dépendent pas encore ; ils y migreront progressivement. La fondation ne
  dépend d'aucun moteur (voir `FOUNDATION_PRINCIPLES.md`).

---

## 2. Flux officiel (figé)

```
INGESTION → EXTRACTION → MEMORY → KNOWLEDGE → REASONING
```

> La **numérotation historique des dossiers** (01, 03, 05, 04, 06…) n'a plus
> d'importance : seul ce **flux logique** fait foi.

```
 Sources brutes
      │
      ▼
 [01] INGESTION    →  objets cognitifs        (index.jsonl)
      │
      ▼
 [03] EXTRACTION   →  candidats cognitifs      (candidates.jsonl)
      │
      ▼
 [05] MEMORY       →  mémoire vivante          (store/memory.json)
      │  (objets validés)
      ▼
 [04] KNOWLEDGE    →  connaissance consolidée  (knowledge.json + graph.json)
      │
      ▼
 [06] REASONING    →  inférences & réponses    (reasoning/*.jsonl + rapports)
```

---

## 3. Rôle, entrée, sortie et contrat de chaque moteur

### INGESTION — moteur d'ingestion universel
- **Rôle** : transformer toute source en objets cognitifs normalisés, classés,
  indexés (12 connecteurs, pipeline universel en 10 étages).
- **Entrée** : fichiers bruts (`02_RAW_SOURCES/`) via connecteurs.
- **Sortie** : objets cognitifs → `index.jsonl`.
- **Contrat aval** : `CognitiveObject` (`id, title, category, tags, source,
  origin_uri, checksum, content, metadata…`).

### EXTRACTION — moteur d'extraction cognitive
- **Rôle** : dériver des éléments cognitifs candidats typés (prompt, doctrine,
  décision, tâche, idée, workflow, leçon, connaissance projet), scorés et
  dédupliqués.
- **Entrée** : `index.jsonl` d'INGESTION (`IngestionRecord.from_dict`).
- **Sortie** : `candidates.jsonl`.
- **Contrat aval** : `CognitiveCandidate` (`id, type, title, content,
  confidence, tags, source_record_id, origin_uri, evidence, dedup_key,
  metadata`).

### MEMORY — mémoire vivante
- **Rôle** : mémoriser, historiser, versionner, fusionner ; gérer doublons,
  provenance, temporalité ; valider (candidat → validé / rejeté / archivé) ;
  rechercher.
- **Entrée** : `candidates.jsonl` d'EXTRACTION (`CandidateInput.from_dict`).
- **Sortie** : `store/memory.json` (+ `history.jsonl`).
- **Contrat aval** : `MemoryObject` (`id, type, title, content, status,
  confidence, tags, version, checksum, dedup_key, provenance[], links[],
  revisions[], metadata`).

### KNOWLEDGE — connaissance consolidée
- **Rôle** : consolider (≠ valider) : taxonomie par domaine, promotion,
  **canonisation** (fusion avec historique/provenance/versions), structuration
  des relations, **vue sémantique** (graphe), cohérence (doublons/conflits),
  requêtage.
- **Entrée** : objets **`validated`** de `memory.json` (`MemoryRecord.from_dict`,
  filtre de statut).
- **Sortie** : `knowledge.json` + `graph.json`.
- **Contrat aval** : `KnowledgeEntry` (`id, domain, title, content, tags,
  confidence, canonical_key, sources[], relations[], revisions[]`) et
  `SemanticView` (`nodes, edges, by_domain, by_tag`).

### REASONING — raisonnement symbolique
- **Rôle** : inférer, relier, répondre, alerter — **sans créer de connaissance**.
  Inférence sur graphe (transitivité, obsolescence), réponses ancrées avec
  citations et chaînes de raisonnement, lacunes, contradictions, priorisation.
- **Entrée** : `knowledge.json` + `graph.json` de KNOWLEDGE (lecture seule).
- **Sortie** : inférences (`reasoning/inferences.jsonl`) + rapports.
- **Contrat aval** : `Inference` et `Answer` (tracés : `derivation`, `evidence`,
  `citations`).

---

## 4. Contrat de données entre moteurs

| De → Vers | Fichier échangé | Reconstruction (lecture) |
|-----------|-----------------|--------------------------|
| INGESTION → EXTRACTION | `index.jsonl` | `IngestionRecord.from_dict` |
| EXTRACTION → MEMORY | `candidates.jsonl` | `CandidateInput.from_dict` |
| MEMORY → KNOWLEDGE | `memory.json` (statut `validated`) | `MemoryRecord.from_dict` |
| KNOWLEDGE → REASONING | `knowledge.json` + `graph.json` | `KnowledgeNode.from_entry` / `Edge.from_dict` |

Règle d'or : **un moteur ne connaît que le *format* de sortie du précédent**,
jamais son code. Chaque contrat est **tolérant** (champs absents comblés, champs
inconnus ignorés) pour absorber les évolutions sans casse.

---

## 5. Dépôts GitHub associés

Tous **privés**, sous le compte **`serorcreative`**, branche `main`, dépôts
**séparés** (un moteur = un dépôt).

| Moteur | Dépôt | Package | CLI |
|--------|-------|---------|-----|
| INGESTION | `serorcreative/SCC_INGESTION` | `scc_ingestion` | `scc-ingest` |
| EXTRACTION | `serorcreative/SCC_EXTRACTION` | `scc_extraction` | `scc-extract` |
| MEMORY | `serorcreative/SCC_MEMORY` | `scc_memory` | `scc-memory` |
| KNOWLEDGE | `serorcreative/SCC_KNOWLEDGE` | `scc_knowledge` | `scc-knowledge` |
| REASONING | `serorcreative/SCC_REASONING` | `scc_reasoning` | `scc-reasoning` |

**Couche transverse** (système, hors flux cognitif) :

| Composant | Dépôt | Package | CLI |
|-----------|-------|---------|-----|
| ORCHESTRATOR | `serorcreative/SCC_ORCHESTRATOR` | `scc_orchestrator` | `scc-orchestrate` |
| FOUNDATION | `serorcreative/SCC_FOUNDATION` | `scc_foundation` | — (bibliothèque) |

Outil transverse existant : `SC_CLI` (scaffolding de l'écosystème).

---

## 6. Règles d'indépendance des modules

1. **Aucun import croisé** entre moteurs. La communication passe par fichiers.
2. **Dépôt Git séparé** par moteur ; versionnement et évolution indépendants.
3. **Contrat de données stable** : toute sortie est un format documenté et
   tolérant.
4. **Src-layout uniforme** : `src/<package>/`, `tests/`, `docs/`, `config/`,
   sorties runtime ignorées par Git (`.gitkeep` conservés).
5. **Socle sans dépendance** ; briques lourdes injectées derrière une interface.
6. **Runtime hors Git** : magasins, index, rapports générés ne sont pas versionnés.

---

## 7. Ce que SCC fait

- Ingère et normalise des sources hétérogènes en objets cognitifs traçables.
- Extrait des éléments cognitifs typés, scorés, dédupliqués.
- Entretient une mémoire vivante versionnée, tracée, validable et interrogeable.
- Consolide une connaissance canonique, organisée en domaines et en graphe.
- Raisonne symboliquement : inférences tracées, réponses ancrées, alertes
  (lacunes, contradictions), priorisation.

## 8. Ce que SCC ne fait pas (V1)

- **Aucun appel LLM** dans le socle (l'inférence LLM est une extension future).
- **Pas de génération de connaissance** par REASONING (lecture seule).
- **Pas d'automatisation continue** (watchers en détection ponctuelle ;
  orchestration inter-moteurs déclenchée manuellement).
- **Pas d'interface utilisateur / chat**, pas d'API réseau (prévu : `08_API`).
- **Pas de ré-écriture des sources RAW** ni des dossiers hérités.
- **Pas d'extraction sémantique profonde** (extraction lexicale par marqueurs).

---

## 9. Fondation & couche transverse

Deux composants **hors flux cognitif** complètent l'écosystème.

### SCC_ORCHESTRATOR — orchestrateur transverse
Chaîne les cinq moteurs de bout en bout (`INGESTION → … → REASONING`) **en
process, sans les modifier**, en faisant transiter les fichiers de contrat dans
un répertoire de travail isolé. Emplacement : `00_SYSTEM/orchestrator`. Produit
le premier « tour de cerveau » réel via `scc-orchestrate demo`.

### SCC_FOUNDATION — le langage universel (la fondation)
Définit les **contrats universels** de SCC : objets fondamentaux (`SCC_OBJECT`,
`SCC_IDENTIFIER`, `SCC_METADATA`, `SCC_PROVENANCE`, `SCC_RELATION`, `SCC_STATUS`,
`SCC_EVENT`, `SCC_JOB`, `SCC_RESULT`, `SCC_REPORT`, `SCC_ERROR`), conventions
exécutables (nommage, identifiants, versions, timestamps, confiance, relations,
statuts, rapports, erreurs, compatibilité) et **interfaces de migration**
(Protocols). Emplacement : `00_SYSTEM/foundation`.

Règles constitutionnelles (voir [`FOUNDATION_PRINCIPLES.md`](FOUNDATION_PRINCIPLES.md)) :

- la fondation **ne dépend d'aucun moteur** ; les moteurs **peuvent** en dépendre ;
- les contrats sont **immuables** ; les évolutions sont **additives** ;
- **Protocols plutôt qu'héritage** ; **compatibilité plutôt que réécriture** ;
- **traçabilité obligatoire** ; **conventions exécutables** ;
- toute évolution **majeure** ⇒ nouvelle **version de schéma**.

> **Aucune migration n'a été réalisée** : la fondation existe, les moteurs restent
> inchangés. Les migrations feront l'objet de chantiers dédiés (voir
> `foundation/docs/MIGRATION.md` et `FUTURE_REFACTORING.md`).

---

## 10. Où BrainAI se branchera

**BrainAI** est la couche d'intelligence augmentée (LLM) qui se pose **au-dessus**
de SCC, sans jamais le remplacer. Points d'ancrage prévus :

- **REASONING — interface `Rule`** : point d'entrée principal. Un raisonneur LLM
  implémente le même contrat `Rule` (dépendance isolée), branché sans toucher au
  socle. Exigence maintenue : toute inférence LLM porte `derivation` + `evidence`.
- **KNOWLEDGE — vue sémantique / recherche** : BrainAI consomme `graph.json` et
  la recherche pour du RAG ancré (réponses citées).
- **EXTRACTION — extracteurs** : un extracteur LLM peut compléter la détection
  lexicale, derrière l'interface d'extracteur.
- **MEMORY — recherche** : point d'extension vers une recherche par embeddings.

- **FOUNDATION — langage universel** : socle commun de contrats. À terme, BrainAI
  produit/consomme des `SccObject` et respecte les conventions de la fondation,
  au même titre que les moteurs migrés.

Dans tous les cas : **BrainAI consomme les contrats de sortie de SCC**, comme un
moteur consomme le précédent — par données, sans couplage de code.

---

## 11. État actuel des modules

| Composant | Statut | Tests | Dépôt |
|-----------|--------|-------|-------|
| INGESTION | ✅ V1 construit, testé, documenté | 59 verts | privé, poussé |
| EXTRACTION | ✅ V1 construit, testé, documenté | 59 verts | privé, poussé |
| MEMORY | ✅ V1 construit, testé, documenté | 63 verts | privé, poussé |
| KNOWLEDGE | ✅ V1 construit, testé, documenté | 54 verts | privé, poussé |
| REASONING | ✅ V1 construit, testé, documenté | 49 verts | privé, poussé |
| ORCHESTRATOR | ✅ V1 construit, testé, documenté | 14 verts | privé, poussé |
| **FOUNDATION** | ✅ V1 construit, testé, documenté | 98 verts | privé, poussé |

**Total : 396 tests, tous verts.** Le flux cognitif est complet de bout en bout,
l'orchestrateur le fait tourner, et la fondation définit le langage universel.
Chaque composant est autonome, sans dépendance externe.

Modules non encore construits (dossiers présents, vides) : `07_AGENTS`,
`08_API`, `09_MONITORING`, `10_BACKUPS`.

---

## 12. Prochaine étape recommandée

Le flux de bout en bout et l'orchestrateur sont désormais en place ; la fondation
est posée. Par ordre de valeur :

1. **`08_API`** — exposer recherche/raisonnement (contrat de sortie stable).
2. **Branchement BrainAI** — première `Rule` LLM dans REASONING (RAG ancré).
3. **Migration vers la fondation** — chantiers dédiés, par petits pas
   rétrocompatibles (voir `FUTURE_REFACTORING.md` : RF-001…RF-009).
4. **Automatisation** — activer les watchers et la planification.
5. **Ménage** — consolider les anciens dossiers numérotés vides (reporté).

---

*Fin de la carte. Ce document est la porte d'entrée pour reprendre SCC ; le
détail vit dans le `README.md` et le dossier `docs/` de chaque dépôt.*
