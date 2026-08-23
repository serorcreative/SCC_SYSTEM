# SCC-CAP-0035 — Détection de lacunes

| Champ | Valeur |
|-------|--------|
| **Identifiant** | SCC-CAP-0035 |
| **Catégorie** | E — Raisonnement & Inférence |
| **Moteur(s) concerné(s)** | SCC_REASONING |
| **Niveau de maturité** | Stable (V1) |
| **Statut** | Disponible |
| **Version** | 1.0 |

**Objectif.** Repérer les manques dans la connaissance.

**Description.** SCC détecte les nœuds isolés (savoir non relié), les relations
pendantes (savoir manquant) et les entrées de faible confiance (savoir fragile).

**Entrées.** Le graphe de connaissance.
**Sorties.** Une liste de lacunes tracées par identifiants.
**Contrats de données utilisés.** Nœuds/arêtes du graphe.
**Prérequis.** Graphe chargé.
**Dépendances.** [[SCC-CAP-0030]].
**Limitations.** Lacunes structurelles/attributaires ; pas de détection de manque
sémantique en V1.
**Composants consommateurs.** Gouvernance qualité, planification ; en cible :
suggestions d'acquisition BrainAI.
**Doctrines liées.** [[SCC-DOC-0016]], [[SCC-DOC-0030]].
**ADR liés.** Aucun à ce jour.
**Exemples d'utilisation.** Signaler un concept sans aucune relation, à enrichir.
