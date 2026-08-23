# SCC-CAP-0050 — Traçabilité de bout en bout

| Champ | Valeur |
|-------|--------|
| **Identifiant** | SCC-CAP-0050 |
| **Catégorie** | H — Assurance & Gouvernance |
| **Moteur(s) concerné(s)** | Transverse (tous) |
| **Niveau de maturité** | Stable (V1) |
| **Statut** | Disponible |
| **Version** | 1.0 |

**Objectif.** Remonter de n'importe quelle conclusion jusqu'à la source brute.

**Description.** En chaînant provenance mémoire, sources de connaissance et citations
de raisonnement, SCC permet de reconstituer le lignage complet d'une affirmation —
de la réponse jusqu'à l'objet cognitif et sa source originelle.

**Entrées.** Une sortie (réponse, inférence, entrée de connaissance).
**Sorties.** Le lignage jusqu'à la source.
**Contrats de données utilisés.** Provenance, sources, citations, empreintes.
**Prérequis.** Chaîne complète exécutée.
**Dépendances.** [[SCC-CAP-0019]], [[SCC-CAP-0032]], [[SCC-CAP-0003]].
**Limitations.** Traçabilité par chaînage des contrats (pas de graphe de lignage
unifié en V1).
**Composants consommateurs.** Audit, conformité ; en cible : explicabilité BrainAI.
**Doctrines liées.** [[SCC-DOC-0016]], [[SCC-DOC-0006]].
**ADR liés.** Aucun à ce jour.
**Exemples d'utilisation.** Depuis une réponse citée, remonter à l'entrée de
connaissance, à l'objet mémoire, puis au fichier source.
