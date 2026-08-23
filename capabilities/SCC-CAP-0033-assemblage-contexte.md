# SCC-CAP-0033 — Assemblage de contexte

| Champ | Valeur |
|-------|--------|
| **Identifiant** | SCC-CAP-0033 |
| **Catégorie** | E — Raisonnement & Inférence |
| **Moteur(s) concerné(s)** | SCC_REASONING |
| **Niveau de maturité** | Stable (V1) |
| **Statut** | Disponible |
| **Version** | 1.0 |

**Objectif.** Rassembler le voisinage pertinent d'un point d'ancrage.

**Description.** SCC collecte le voisinage (non dirigé) d'un nœud jusqu'à une
profondeur donnée — le matériau qu'un raisonneur (symbolique ou, plus tard, LLM)
exploite autour d'un sujet.

**Entrées.** Un nœud + une profondeur.
**Sorties.** L'ensemble des nœuds de contexte.
**Contrats de données utilisés.** Nœuds du graphe.
**Prérequis.** Graphe chargé.
**Dépendances.** [[SCC-CAP-0030]].
**Limitations.** Contexte structurel (voisinage) ; pas de sélection sémantique en V1.
**Composants consommateurs.** Réponses ancrées ; en cible : fenêtre de contexte pour
un LLM.
**Doctrines liées.** [[SCC-DOC-0029]], [[SCC-DOC-0007]].
**ADR liés.** Aucun à ce jour.
**Exemples d'utilisation.** Fournir à un modèle le voisinage d'un concept avant de
répondre.
