# SCC-CAP-0023 — Promotion en connaissance

| Champ | Valeur |
|-------|--------|
| **Identifiant** | SCC-CAP-0023 |
| **Catégorie** | D — Connaissance & Sémantique |
| **Moteur(s) concerné(s)** | SCC_KNOWLEDGE |
| **Niveau de maturité** | Stable (V1) |
| **Statut** | Disponible |
| **Version** | 1.0 |

**Objectif.** Transformer un objet mémoire validé en entrée de connaissance canonique.

**Description.** SCC promeut les objets au statut `validated` en entrées de
connaissance : consolidées, tracées (sources), versionnées et prêtes pour le graphe.

**Entrées.** Objets mémoire `validated` (`memory.json`).
**Sorties.** Entrées de connaissance (`knowledge.json`).
**Contrats de données utilisés.** `MemoryRecord` (in) → `KnowledgeEntry` (out).
**Prérequis.** Objets validés ([[SCC-CAP-0020]]).
**Dépendances.** [[SCC-CAP-0015]], [[SCC-CAP-0024]].
**Limitations.** Ne consomme que le statut `validated` (filtre configurable).
**Composants consommateurs.** SCC_REASONING ; en cible : base de savoir BrainAI.
**Doctrines liées.** [[SCC-DOC-0002]], [[SCC-DOC-0018]].
**ADR liés.** Aucun à ce jour.
**Exemples d'utilisation.** Constituer la base de connaissance à partir de la
mémoire validée d'un projet.
