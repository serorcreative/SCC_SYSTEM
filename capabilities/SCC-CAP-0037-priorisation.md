# SCC-CAP-0037 — Priorisation

| Champ | Valeur |
|-------|--------|
| **Identifiant** | SCC-CAP-0037 |
| **Catégorie** | E — Raisonnement & Inférence |
| **Moteur(s) concerné(s)** | SCC_REASONING |
| **Niveau de maturité** | Stable (V1) |
| **Statut** | Disponible |
| **Version** | 1.0 |

**Objectif.** Classer les connaissances par importance.

**Description.** SCC ordonne les nœuds par un score combinant confiance et centralité
dans le graphe : ce qui est à la fois fiable et central remonte en tête.

**Entrées.** Le graphe + un nombre de résultats.
**Sorties.** Un classement pondéré des nœuds.
**Contrats de données utilisés.** Nœuds + centralité.
**Prérequis.** Graphe chargé.
**Dépendances.** [[SCC-CAP-0030]], [[SCC-CAP-0013]].
**Limitations.** Centralité de degré en V1 (pas de PageRank ni de récence).
**Composants consommateurs.** Rapports, tableaux de bord ; en cible : focalisation
de l'attention BrainAI.
**Doctrines liées.** [[SCC-DOC-0016]].
**ADR liés.** Aucun à ce jour.
**Exemples d'utilisation.** Mettre en avant les connaissances les plus structurantes
d'un domaine.
