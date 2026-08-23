# SCC-CAP-0022 — Recherche en mémoire

| Champ | Valeur |
|-------|--------|
| **Identifiant** | SCC-CAP-0022 |
| **Catégorie** | C — Mémoire & Persistance |
| **Moteur(s) concerné(s)** | SCC_MEMORY |
| **Niveau de maturité** | Stable (V1) |
| **Statut** | Disponible |
| **Version** | 1.0 |

**Objectif.** Interroger la mémoire par critères multiples.

**Description.** SCC filtre les objets par type, statut, tags, sous-chaîne de texte
et confiance minimale, résultats triés par confiance puis fraîcheur.

**Entrées.** Des critères (type, statut, tags, texte, seuil, limite).
**Sorties.** Une liste d'objets ordonnée.
**Contrats de données utilisés.** `MemoryObject`.
**Prérequis.** Mémoire peuplée.
**Dépendances.** [[SCC-CAP-0015]].
**Limitations.** Recherche lexicale/attributaire ; pas de recherche vectorielle en
V1 (extension prévue).
**Composants consommateurs.** Applications, Agents ; en cible : RAG BrainAI.
**Doctrines liées.** [[SCC-DOC-0029]], [[SCC-DOC-0016]].
**ADR liés.** Aucun à ce jour.
**Exemples d'utilisation.** Retrouver toutes les décisions validées mentionnant un
terme.
