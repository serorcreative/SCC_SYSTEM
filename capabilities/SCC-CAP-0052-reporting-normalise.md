# SCC-CAP-0052 — Reporting normalisé

| Champ | Valeur |
|-------|--------|
| **Identifiant** | SCC-CAP-0052 |
| **Catégorie** | H — Assurance & Gouvernance |
| **Moteur(s) concerné(s)** | Transverse (tous) |
| **Niveau de maturité** | Stable (V1) |
| **Statut** | Disponible |
| **Version** | 1.0 |

**Objectif.** Produire des rapports d'exécution homogènes, machine et humain.

**Description.** Chaque moteur génère des rapports en **JSON** (machines) et
**Markdown** (humains) — volumétrie, vérifications, statistiques — selon un contrat
de rapport commun (`Report`/`Check`).

**Entrées.** L'état d'un composant après exécution.
**Sorties.** Un rapport JSON + un rapport Markdown.
**Contrats de données utilisés.** `Report`/`Check` ; payload JSON.
**Prérequis.** Une exécution réalisée.
**Dépendances.** Le composant rapporteur.
**Limitations.** Contenu propre à chaque moteur ; format de rapport commun mais non
encore unifié via la Fondation (RF-001).
**Composants consommateurs.** Tableaux de bord, CI, humains ; en cible : supervision
BrainAI.
**Doctrines liées.** [[SCC-DOC-0013]], [[SCC-DOC-0016]].
**ADR liés.** Aucun à ce jour.
**Exemples d'utilisation.** Lire le rapport d'ingestion en Markdown ; exploiter le
JSON dans un tableau de bord.
