# SCC-CAP-0015 — Mémorisation

| Champ | Valeur |
|-------|--------|
| **Identifiant** | SCC-CAP-0015 |
| **Catégorie** | C — Mémoire & Persistance |
| **Moteur(s) concerné(s)** | SCC_MEMORY |
| **Niveau de maturité** | Stable (V1) |
| **Statut** | Disponible |
| **Version** | 1.0 |

**Objectif.** Persister durablement les candidats cognitifs en objets de mémoire.

**Description.** SCC transforme les candidats en objets de mémoire persistants,
identifiés, empreints et interrogeables, dans un magasin remplaçable.

**Entrées.** Candidats (`candidates.jsonl`).
**Sorties.** Objets de mémoire (`store/memory.json`).
**Contrats de données utilisés.** `CandidateInput` (in) → `MemoryObject` (out).
**Prérequis.** Candidats disponibles.
**Dépendances.** [[SCC-CAP-0012]].
**Limitations.** Magasin fichier JSON en V1 (remplaçable derrière l'interface).
**Composants consommateurs.** SCC_KNOWLEDGE ; en cible : mémoire de BrainAI/Agents.
**Doctrines liées.** [[SCC-DOC-0002]], [[SCC-DOC-0016]].
**ADR liés.** Aucun à ce jour.
**Exemples d'utilisation.** Mémoriser les décisions extraites d'un projet.
