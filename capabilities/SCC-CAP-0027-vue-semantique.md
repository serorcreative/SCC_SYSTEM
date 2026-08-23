# SCC-CAP-0027 — Vue sémantique (graphe)

| Champ | Valeur |
|-------|--------|
| **Identifiant** | SCC-CAP-0027 |
| **Catégorie** | D — Connaissance & Sémantique |
| **Moteur(s) concerné(s)** | SCC_KNOWLEDGE |
| **Niveau de maturité** | Stable (V1) |
| **Statut** | Disponible |
| **Version** | 1.0 |

**Objectif.** Construire automatiquement le graphe reliant les connaissances.

**Description.** SCC assemble un graphe : nœuds (entrées), arêtes explicites (liens)
et dérivées (tags partagés), regroupements par domaine et index par tag —
préparant le raisonnement sans faire d'inférence.

**Entrées.** La base de connaissance consolidée.
**Sorties.** Un graphe sémantique (`graph.json`).
**Contrats de données utilisés.** `SemanticView` → `graph.json`.
**Prérequis.** Connaissance consolidée + relations structurées.
**Dépendances.** [[SCC-CAP-0025]], [[SCC-CAP-0026]].
**Limitations.** Arêtes dérivées par tags significatifs (bruit filtré) ; pas de
similarité sémantique en V1.
**Composants consommateurs.** SCC_REASONING ; en cible : navigation/graphe BrainAI.
**Doctrines liées.** [[SCC-DOC-0016]], [[SCC-DOC-0029]].
**ADR liés.** Aucun à ce jour.
**Exemples d'utilisation.** Fournir au raisonnement un graphe concepts/projets/
doctrines/workflows.
