# SCC-CAP-0012 — Extraction d'éléments cognitifs typés

| Champ | Valeur |
|-------|--------|
| **Identifiant** | SCC-CAP-0012 |
| **Catégorie** | B — Structuration cognitive |
| **Moteur(s) concerné(s)** | SCC_EXTRACTION |
| **Niveau de maturité** | Stable (V1) |
| **Statut** | Disponible |
| **Version** | 1.0 |

**Objectif.** Dériver des éléments cognitifs candidats typés à partir d'objets
cognitifs.

**Description.** SCC détecte, par marqueurs et motifs configurables, huit types
d'éléments : prompt, doctrine, décision, tâche, idée, workflow, leçon, connaissance
projet. Chaque candidat est tracé (source, preuve).

**Entrées.** Objets cognitifs (`index.jsonl`).
**Sorties.** Candidats typés (`candidates.jsonl`).
**Contrats de données utilisés.** `IngestionRecord` (in) → `CognitiveCandidate` (out).
**Prérequis.** Index d'ingestion disponible.
**Dépendances.** [[SCC-CAP-0011]].
**Limitations.** Détection lexicale par marqueurs ; pas d'extraction sémantique
profonde en V1.
**Composants consommateurs.** SCC_MEMORY ; en cible : extracteurs LLM, Agents.
**Doctrines liées.** [[SCC-DOC-0002]], [[SCC-DOC-0026]], [[SCC-DOC-0029]].
**ADR liés.** Aucun à ce jour.
**Exemples d'utilisation.** Extraire les « décisions » et « doctrines » d'un corpus
de notes.
