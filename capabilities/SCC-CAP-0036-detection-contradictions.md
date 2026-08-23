# SCC-CAP-0036 — Détection de contradictions

| Champ | Valeur |
|-------|--------|
| **Identifiant** | SCC-CAP-0036 |
| **Catégorie** | E — Raisonnement & Inférence |
| **Moteur(s) concerné(s)** | SCC_REASONING |
| **Niveau de maturité** | Stable (V1) |
| **Statut** | Disponible |
| **Version** | 1.0 |

**Objectif.** Repérer les contradictions dans la connaissance.

**Description.** SCC exploite les relations explicites `contradicts` et les cycles de
remplacement mutuel (`supersedes` réciproque), en traçant les identifiants concernés.

**Entrées.** Le graphe de connaissance.
**Sorties.** Une liste de contradictions tracées.
**Contrats de données utilisés.** Arêtes du graphe.
**Prérequis.** Graphe chargé.
**Dépendances.** [[SCC-CAP-0030]].
**Limitations.** Contradictions **déclarées/structurelles** ; pas de détection
sémantique de contradiction en V1.
**Composants consommateurs.** Alertes, gouvernance ; en cible : arbitrage BrainAI.
**Doctrines liées.** [[SCC-DOC-0016]], [[SCC-DOC-0014]].
**ADR liés.** Aucun à ce jour.
**Exemples d'utilisation.** Alerter sur deux décisions marquées comme se contredisant.
