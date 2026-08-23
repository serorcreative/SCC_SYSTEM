# SCC-CAP-0028 — Contrôle de cohérence

| Champ | Valeur |
|-------|--------|
| **Identifiant** | SCC-CAP-0028 |
| **Catégorie** | D — Connaissance & Sémantique |
| **Moteur(s) concerné(s)** | SCC_KNOWLEDGE |
| **Niveau de maturité** | Stable (V1) |
| **Statut** | Disponible |
| **Version** | 1.0 |

**Objectif.** Détecter doublons canoniques et conflits potentiels dans la connaissance.

**Description.** SCC repère les entrées de même domaine partageant une clé canonique
(anomalie) et, dans les domaines normatifs, les paires au sujet proche mais au
contenu divergent (conflit potentiel).

**Entrées.** La base de connaissance.
**Sorties.** Un rapport de cohérence (doublons, conflits).
**Contrats de données utilisés.** `CoherenceResult`, `Report`.
**Prérequis.** Connaissance consolidée.
**Dépendances.** [[SCC-CAP-0025]].
**Limitations.** Détection lexicale (similarité de titre) en V1 ; pas d'analyse
sémantique fine.
**Composants consommateurs.** Raisonnement (contradictions), gouvernance qualité.
**Doctrines liées.** [[SCC-DOC-0016]], [[SCC-DOC-0014]].
**ADR liés.** Aucun à ce jour.
**Exemples d'utilisation.** Signaler deux doctrines contradictoires sur le même sujet.
