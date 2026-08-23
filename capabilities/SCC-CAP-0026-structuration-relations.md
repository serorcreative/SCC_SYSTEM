# SCC-CAP-0026 — Structuration des relations

| Champ | Valeur |
|-------|--------|
| **Identifiant** | SCC-CAP-0026 |
| **Catégorie** | D — Connaissance & Sémantique |
| **Moteur(s) concerné(s)** | SCC_KNOWLEDGE |
| **Niveau de maturité** | Stable (V1) |
| **Statut** | Disponible |
| **Version** | 1.0 |

**Objectif.** Traduire les liens entre objets mémoire en relations de connaissance.

**Description.** Après consolidation, SCC résout les liens mémoire en relations
entre entrées de connaissance (les cibles existant alors), de façon idempotente.

**Entrées.** Liens des objets mémoire + entrées de connaissance.
**Sorties.** Relations de connaissance (explicites).
**Contrats de données utilisés.** `Relation` (KNOWLEDGE).
**Prérequis.** Consolidation réalisée.
**Dépendances.** [[SCC-CAP-0021]], [[SCC-CAP-0025]].
**Limitations.** Traduit les liens existants ; ne crée pas de relation nouvelle.
**Composants consommateurs.** Vue sémantique, raisonnement.
**Doctrines liées.** [[SCC-DOC-0018]], [[SCC-DOC-0016]].
**ADR liés.** Aucun à ce jour.
**Exemples d'utilisation.** Propager une relation « dérive de » de la mémoire vers
le graphe de connaissance.
