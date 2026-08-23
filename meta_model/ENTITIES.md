# SCC — Entités officielles

> Partie du métamodèle SCC (M2). Réf. chantier : `SCC-CORE-META-MODEL-001`.
> Version : 1.0 — 2026-07-06. Voir [`META_MODEL.md`](META_MODEL.md).

Les **quinze entités** fondamentales de SCC. Chaque entité précise : son
**identité** (schéma d'identifiant), sa **définition**, ses **attributs clés**, son
**niveau** (M1 modèle / M0 instance), et le **catalogue/artefact** qu'elle recouvre.

Convention : toute entité porte `id`, `type`, `status` (SCC_STATUS) et `version`.

---

## Entités normatives & de savoir-faire (niveau M1)

### 1. Doctrine
- **Identité** : `SCC-DOC-NNNN`.
- **Définition** : règle normative opposable de l'architecture SCC.
- **Attributs** : titre, règle, objectif, statut (Adoptée…), version.
- **Recouvre** : `00_SYSTEM/doctrines/`.

### 2. Capability
- **Identité** : `SCC-CAP-NNNN`.
- **Définition** : *ce que* SCC sait faire (un service), indépendant de
  l'implémentation.
- **Attributs** : catégorie (famille A–H), moteur porteur, statut
  (`Disponible`/`Latente`).
- **Recouvre** : `00_SYSTEM/capabilities/`.

### 3. Skill
- **Identité** : `SCC-SKILL-NNNN`.
- **Définition** : *comment* une capacité est réalisée (procédure).
- **Attributs** : famille (verbe), procédure, maturité, invocation.
- **Recouvre** : `00_SYSTEM/skills/`.

### 4. Workflow
- **Identité** : `SCC-WF-NNNN`.
- **Définition** : *comment* des Skills s'enchaînent pour un objectif métier (plan
  d'exécution).
- **Attributs** : domaine, déclencheur, étapes, points de contrôle, maturité.
- **Recouvre** : `00_SYSTEM/workflows/`.

### 5. Agent
- **Identité** : `SCC-AGENT-NNNN`.
- **Définition** : rôle fonctionnel incarnable par une IA.
- **Attributs** : famille, permissions, autonomie (A0–A4), confiance (T1–T3).
- **Recouvre** : `00_SYSTEM/agents/`.

### 6. ADR
- **Identité** : `ADR-NNNN`.
- **Définition** : enregistrement immuable d'une décision d'architecture.
- **Attributs** : statut (Proposé/Accepté/Remplacé…), contexte, décision.
- **Recouvre** : `00_SYSTEM/decisions/` (à matérialiser).

---

## Entités de construction & d'exécution (niveau M1)

### 7. Module
- **Identité** : `SCC_<NOM>` (dépôt/paquet).
- **Définition** : unité de construction et de livraison versionnée (un dépôt).
- **Attributs** : version (SemVer), étape de maturité, statut (gelé/actif).
- **Recouvre** : les sept dépôts (`SCC_FOUNDATION`, `SCC_INGESTION`, …,
  `SCC_ORCHESTRATOR`).

### 8. Engine — *is_a* Module
- **Identité** : `SCC_<NOM>` (moteur cognitif).
- **Définition** : Module qui exécute une étape du **flux cognitif**.
- **Attributs** : position dans le flux, contrats consommés/produits.
- **Recouvre** : INGESTION, EXTRACTION, MEMORY, KNOWLEDGE, REASONING. *(Foundation
  et Orchestrator sont des Modules non-Engines.)*

### 9. API
- **Identité** : `api:<nom>` (futur `08_API`).
- **Définition** : interface d'exposition des services SCC à des consommateurs
  externes.
- **Attributs** : points d'accès, contrats exposés, contrôle d'accès.
- **Recouvre** : le futur module `08_API` (et l'Agent API).

### 10. Runtime
- **Identité** : `runtime:<nom>`.
- **Définition** : environnement d'exécution qui fait tourner Modules, Workflows et
  Agents.
- **Attributs** : capacités d'orchestration, isolation, journalisation.
- **Recouvre** : l'Orchestrateur (V1) et, à terme, le Runtime BrainAI.

### 11. BrainAI — *is_a* Runtime
- **Identité** : `brainai`.
- **Définition** : intelligence supervisante qui **incarne** des Agents et
  **orchestre** les Workflows via le Runtime.
- **Attributs** : agents incarnés, autonomie, garde-fous (T3 humain).
- **Recouvre** : l'Agent Superviseur ([SCC-AGENT-0020]) et le futur moteur BrainAI.

---

## Entités de données & de contrat

### 12. Contract (niveau M1/M2)
- **Identité** : `contract:<nom>` (ex. `contract:index.jsonl`,
  `contract:scc_object`).
- **Définition** : **format d'échange** documenté et versionné entre Modules.
- **Attributs** : format (JSON/JSONL), `schema_version`, champs, tolérance.
- **Recouvre** : `index.jsonl`, `candidates.jsonl`, `memory.json`,
  `knowledge.json`, `graph.json`, le schéma `SccObject`.

### 13. Data Object (niveau M0) — *conforms_to* Contract
- **Identité** : identifiant d'instance (`cog_…`, `cand_…`, `mem_…`, `kno_…`,
  `inf_…`, `obj_…`).
- **Définition** : **instance de donnée** circulant dans le flux, conforme à un
  Contract.
- **Attributs** : contenu, provenance, empreinte, confiance, version, statut.
- **Recouvre** : objets cognitifs, candidats, objets de mémoire, entrées de
  connaissance, inférences.

### 14. Report (niveau M0/M1)
- **Identité** : `SCC-REP-…` ou identifiant de run.
- **Définition** : artefact de compte rendu (vérifications, statistiques).
- **Attributs** : statut `ok`, checks, format (JSON+Markdown).
- **Recouvre** : rapports d'ingestion/extraction/mémoire/connaissance/raisonnement/
  orchestration.

### 15. Project (niveau M1)
- **Identité** : `project:<nom>` (ex. `project:scc`).
- **Définition** : **contexte** regroupant Modules, Data Objects, Workflows et
  connaissances autour d'un but.
- **Attributs** : objectif, périmètre, composants rattachés.
- **Recouvre** : SCC lui-même, et les projets métier (`10_PROJETS`, domaine de
  connaissance `project`).

---

## Taxonomie (relations `is_a` / `conforms_to`)

```
Module
 └── Engine                (INGESTION, EXTRACTION, MEMORY, KNOWLEDGE, REASONING)
Runtime
 └── BrainAI               (incarne des Agents)
Contract
 └── (typé par) Data Object   via  conforms_to
```

- **Engine is_a Module** : tout moteur est un module, mais tout module n'est pas un
  moteur (Foundation = bibliothèque de contrats ; Orchestrator = module d'exécution).
- **BrainAI is_a Runtime** : BrainAI est un runtime particulier qui, en plus,
  **incarne** des Agents.
- **Data Object conforms_to Contract** : une instance de donnée respecte le format
  et la `schema_version` d'un contrat.

## Auto-description

Le métamodèle est **auto-descriptif** : les entités *Doctrine, Capability, Skill,
Workflow, Agent, ADR* sont elles-mêmes des nœuds du graphe SCC, reliés par des
relations officielles. Le cerveau se décrit avec sa propre grammaire — condition
de son exploitation par BrainAI.
