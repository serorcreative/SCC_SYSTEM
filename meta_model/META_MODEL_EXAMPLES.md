# SCC — Exemples du métamodèle

> Partie du métamodèle SCC (M2). Réf. chantier : `SCC-CORE-META-MODEL-001`.
> Version : 1.0 — 2026-07-06. Illustrations concrètes, ancrées dans les catalogues
> réels de `00_SYSTEM/`.

Chaque exemple montre des **triplets valides** `(Sujet, relation, Objet)` reliant
des entités existantes. Notation : `A —relation→ B`.

---

## Exemple 1 — Voisinage d'un Skill

Skill « Répondre à une question avec citations » ([SCC-SKILL-0021]) :

```
SCC-SKILL-0021 —uses→ SCC-CAP-0032   (réponses ancrées)
SCC-SKILL-0021 —uses→ SCC-CAP-0034   (chaînes de raisonnement)
SCC-SKILL-0021 —uses→ SCC-CAP-0030   (traversée de graphe)
SCC-CAP-0032   —implements⁻¹→ SCC_REASONING   (l'Engine fournit la capacité)
SCC-DOC-0016   —governs→ SCC-SKILL-0021        (traçabilité obligatoire)
SCC-WF-0002    —uses→ SCC-SKILL-0021           (le Workflow compose le Skill)
```
*Lecture BrainAI* : pour répondre, invoquer SCC-SKILL-0021, qui mobilise trois
capacités fournies par le moteur REASONING, sous la doctrine de traçabilité.

## Exemple 2 — Composition d'un Workflow

Workflow « Orchestration complète SCC » ([SCC-WF-0001]) :

```
SCC-WF-0001 —orchestrates→ SCC-SKILL-0002   (ingérer un répertoire)
SCC-WF-0001 —orchestrates→ SCC-SKILL-0006   (extraire)
SCC-WF-0001 —orchestrates→ SCC-SKILL-0010   (mémoriser)
SCC-WF-0001 —orchestrates→ SCC-SKILL-0016   (consolider)
SCC-WF-0001 —orchestrates→ SCC-SKILL-0021   (répondre)
SCC-WF-0001 —requires→ contract:index.jsonl … contract:graph.json
SCC-WF-0001 —produces→ Report(orchestration)
SCC-AGENT-0018 —orchestrates→ SCC-WF-0001    (l'Orchestrateur conduit le plan)
```

## Exemple 3 — Chaîne cognitive & contrats

```
SCC_INGESTION —is_a→ Module
SCC_INGESTION —implements→ SCC-CAP-0001 … SCC-CAP-0011
SCC_INGESTION —produces→ contract:index.jsonl
SCC_EXTRACTION —consumes→ contract:index.jsonl        (lecture seule)
SCC_EXTRACTION —produces→ contract:candidates.jsonl
SCC_MEMORY —consumes→ contract:candidates.jsonl
SCC_KNOWLEDGE —consumes→ contract:memory.json          (objets validés)
SCC_REASONING —consumes→ contract:knowledge.json, contract:graph.json
```
*Invariant* : chaque flèche `consumes` respecte la compatibilité de schéma et la
lecture seule.

## Exemple 4 — Traçabilité par provenance (M0)

Chaîne de `derives_from` d'une inférence jusqu'à la source brute :

```
inf_9f2a (inférence)
  —derives_from→ kno_141252 (entrée de connaissance)
  —derives_from→ mem_318859 (objet de mémoire)
  —derives_from→ cand_77c1  (candidat cognitif)
  —derives_from→ cog_5b63   (objet cognitif)
  —derives_from→ source:doctrines.md (source brute)
```
*Propagation* : la **confiance** se combine par produit le long de la chaîne ; la
**réponse citée** expose ce sous-graphe comme justification.

## Exemple 5 — Gouvernance & décisions

```
ADR-0000 —governs→ (processus ADR)          (méta-ADR d'adoption)
ADR-0000 —references→ SCC-DOC-0009           (ADR obligatoire)
ADR-0007 —supersedes→ ADR-0003               (décision remplacée, conservée)
SCC-DOC-0019 —governs→ ADR                   (décisions immuables)
```
*(ADR à matérialiser dans `00_SYSTEM/decisions/`.)*

## Exemple 6 — Agents & incarnation

```
BrainAI —is_a→ Runtime
BrainAI —incarnates→ SCC-AGENT-0020 (Superviseur)
BrainAI —orchestrates→ SCC-WF-0002
SCC-AGENT-0010 (Raisonnement) —uses→ SCC-SKILL-0021
SCC-AGENT-0010 —consumes→ contract:knowledge.json   (lecture seule)
SCC-AGENT-0016 (Sécurité) —validates→ Module         (veto bloquant)
★ toute arête à effet externe (publication) → validation humaine (T3) ★
```

## Exemple 7 — Exposition par l'API

```
api:scc —exposes→ SCC-CAP-0029 (recherche de connaissance)
api:scc —exposes→ SCC-CAP-0032 (réponses ancrées)
api:scc —exposes→ contract:knowledge.json  (lecture seule)
api:scc —consumes→ contract:graph.json
SCC-AGENT-0019 (API) —governs⁻¹→ SCC-DOC-0023 (sécurité), SCC-DOC-0007 (lecture seule)
```

## Exemple 8 — Projet comme contexte

```
project:scc —contains→ SCC_FOUNDATION, SCC_INGESTION, …, SCC_ORCHESTRATOR
project:scc —contains→ SCC-WF-0001 (tour de cerveau)
project:scc —contains→ (Data Objects produits par les runs)
```

---

## Lecture transversale

Ces exemples montrent que **tout se relie** : un objectif métier (Workflow) se
décompose en savoir-faire (Skills) qui réalisent des services (Capabilities)
fournis par des moteurs (Engines), le tout gouverné par des Doctrines/ADR, exécuté
par des Agents incarnés par une intelligence (BrainAI), sur des données (Data
Objects) tracées de bout en bout (`derives_from`), échangées par contrats.

C'est cette **connexité gouvernée** qui fait de SCC un cerveau — et du métamodèle sa
grammaire.
