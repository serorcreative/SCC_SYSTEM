# SCC-CAP-0030 — Traversée de graphe

| Champ | Valeur |
|-------|--------|
| **Identifiant** | SCC-CAP-0030 |
| **Catégorie** | E — Raisonnement & Inférence |
| **Moteur(s) concerné(s)** | SCC_REASONING |
| **Niveau de maturité** | Stable (V1) |
| **Statut** | Disponible |
| **Version** | 1.0 |

**Objectif.** Explorer le graphe de connaissance de façon déterministe.

**Description.** SCC fournit les primitives de traversée : voisinage, atteignabilité
par type de relation, chemins simples, degré et centralité — socle du raisonnement
symbolique.

**Entrées.** Le graphe + un nœud de départ + contraintes (relations, profondeur).
**Sorties.** Voisins, nœuds atteignables, chemins, mesures de centralité.
**Contrats de données utilisés.** `knowledge.json` + `graph.json` (lecture seule).
**Prérequis.** Graphe chargé.
**Dépendances.** [[SCC-CAP-0027]].
**Limitations.** Chemins simples (sans cycle), bornés par une profondeur maximale.
**Composants consommateurs.** Inférence, priorisation, contexte.
**Doctrines liées.** [[SCC-DOC-0007]], [[SCC-DOC-0021]].
**ADR liés.** Aucun à ce jour.
**Exemples d'utilisation.** Trouver tous les chemins `part_of` entre deux concepts.
