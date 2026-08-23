# SCC-WF-0001 — Orchestration complète SCC

| Champ | Valeur |
|-------|--------|
| **Identifiant** | SCC-WF-0001 |
| **Domaine** | A — Cognition & Exploitation |
| **Moteurs SCC concernés** | INGESTION, EXTRACTION, MEMORY, KNOWLEDGE, REASONING, ORCHESTRATOR |
| **Acteurs concernés** | orchestrateur / Agent / BrainAI (humain en supervision) |
| **Déclencheur** | demande de traitement d'une source de bout en bout |
| **Niveau de maturité** | Établi |
| **Version** | 1.0 |

**Objectif.** Transformer une source en connaissance raisonnée, de bout en bout.

**Description.** Plan maître : ingérer, extraire, mémoriser, consolider, raisonner —
en process, sans modifier les moteurs, avec rapport final.

**Préconditions.** Les cinq moteurs présents et importables ; source disponible.
**Postconditions.** Tous les artefacts de contrat produits ; réponses citées ;
rapport d'orchestration écrit.
**Entrées.** Une source (fichier/dossier ou source de démonstration).
**Sorties.** `index.jsonl`, `candidates.jsonl`, `memory.json`, `knowledge.json`,
`graph.json`, inférences + rapport final.

**Skills utilisés.** [[SCC-SKILL-0028]], [[SCC-SKILL-0002]], [[SCC-SKILL-0006]],
[[SCC-SKILL-0010]], [[SCC-SKILL-0011]], [[SCC-SKILL-0016]], [[SCC-SKILL-0021]],
[[SCC-SKILL-0026]], [[SCC-SKILL-0030]].
**Capacités utilisées.** [[SCC-CAP-0038]], [[SCC-CAP-0039]], et familles A→E.

**Étapes détaillées.**
1. *(orchestrateur)* Isoler l'exécution ([[SCC-SKILL-0028]]) et charger les façades.
2. Ingérer la source ([[SCC-SKILL-0002]]) → `index.jsonl`.
3. Extraire ([[SCC-SKILL-0006]]) → `candidates.jsonl`.
4. Mémoriser ([[SCC-SKILL-0010]]) puis valider ([[SCC-SKILL-0011]]) → `memory.json`.
5. Consolider ([[SCC-SKILL-0016]]) → `knowledge.json` + `graph.json`.
6. Raisonner : répondre/analyser ([[SCC-SKILL-0021]]) → inférences.
7. Produire le rapport final ([[SCC-SKILL-0030]]).

**Points de contrôle.** Après chaque étage : contrat produit et valide ; en
production, la **validation mémoire** (étape 4) est un acte **humain** avant
consolidation.
**Critères de réussite.** Les cinq étages `ok` ; artefacts présents ; réponses
citées et tracées jusqu'à la source.
**Exceptions.** Échec d'un étage → arrêt propre + rapport d'échec ; reprise possible
via [[SCC-WF-...]] / [[SCC-SKILL-0027]].
**Doctrines liées.** [[SCC-DOC-0003]], [[SCC-DOC-0002]], [[SCC-DOC-0016]], [[SCC-DOC-0028]].
**ADR liés.** Aucun à ce jour.
