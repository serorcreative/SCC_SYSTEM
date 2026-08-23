# SCC-CAP-0029 — Recherche de connaissance

| Champ | Valeur |
|-------|--------|
| **Identifiant** | SCC-CAP-0029 |
| **Catégorie** | D — Connaissance & Sémantique |
| **Moteur(s) concerné(s)** | SCC_KNOWLEDGE |
| **Niveau de maturité** | Stable (V1) |
| **Statut** | Disponible |
| **Version** | 1.0 |

**Objectif.** Interroger la base de connaissance par critères multiples.

**Description.** SCC filtre les entrées par domaine, tags, texte, confiance minimale
et présence d'un type de relation, résultats triés par confiance puis fraîcheur.

**Entrées.** Des critères (domaine, tags, texte, relation, seuil, limite).
**Sorties.** Une liste d'entrées de connaissance.
**Contrats de données utilisés.** `KnowledgeEntry`.
**Prérequis.** Base peuplée.
**Dépendances.** [[SCC-CAP-0023]].
**Limitations.** Recherche lexicale/attributaire ; pas de recherche vectorielle en
V1 (point d'extension identifié).
**Composants consommateurs.** Applications, Agents ; en cible : RAG ancré BrainAI.
**Doctrines liées.** [[SCC-DOC-0029]], [[SCC-DOC-0016]].
**ADR liés.** Aucun à ce jour.
**Exemples d'utilisation.** Récupérer toutes les doctrines d'architecture liées à un
concept.
