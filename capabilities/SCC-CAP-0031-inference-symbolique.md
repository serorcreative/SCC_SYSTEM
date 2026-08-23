# SCC-CAP-0031 — Inférence symbolique

| Champ | Valeur |
|-------|--------|
| **Identifiant** | SCC-CAP-0031 |
| **Catégorie** | E — Raisonnement & Inférence |
| **Moteur(s) concerné(s)** | SCC_REASONING |
| **Niveau de maturité** | Stable (V1) |
| **Statut** | Disponible |
| **Version** | 1.0 |

**Objectif.** Déduire des faits nouveaux par des règles explicites, sans LLM.

**Description.** SCC applique des règles déterministes (clôture transitive,
obsolescence…) sur le graphe et produit des inférences tracées (chemin de
dérivation + preuves). L'interface `Rule` est le point d'extension d'une future
inférence LLM.

**Entrées.** Le graphe + un ensemble de règles.
**Sorties.** Des inférences tracées (`inferences.jsonl`).
**Contrats de données utilisés.** `Inference`.
**Prérequis.** Graphe chargé.
**Dépendances.** [[SCC-CAP-0030]].
**Limitations.** Symbolique et déterministe ; **aucun LLM** en V1.
**Composants consommateurs.** Rapports, alertes ; en cible : règle LLM ([[SCC-DOC-0029]]).
**Doctrines liées.** [[SCC-DOC-0029]], [[SCC-DOC-0016]], [[SCC-DOC-0021]].
**ADR liés.** Aucun à ce jour.
**Exemples d'utilisation.** Inférer `A part_of C` depuis `A part_of B` et `B part_of C`.
