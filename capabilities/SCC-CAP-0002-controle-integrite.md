# SCC-CAP-0002 — Contrôle d'intégrité

| Champ | Valeur |
|-------|--------|
| **Identifiant** | SCC-CAP-0002 |
| **Catégorie** | A — Acquisition & Perception |
| **Moteur(s) concerné(s)** | SCC_INGESTION |
| **Niveau de maturité** | Stable (V1) |
| **Statut** | Disponible |
| **Version** | 1.0 |

**Objectif.** Garantir qu'une source est présente, lisible, non vide et empreinte.

**Description.** Avant tout traitement, SCC vérifie l'existence, le type fichier, la
non-vacuité et calcule une empreinte (SHA-256), consignées dans un rapport de
vérifications.

**Entrées.** Un chemin de source.
**Sorties.** Un rapport d'intégrité + une empreinte.
**Contrats de données utilisés.** `Report`/`Check` (interne) ; empreinte SHA-256.
**Prérequis.** Chemin accessible.
**Dépendances.** Empreintes ([[SCC-CAP-0045]] en cible Fondation).
**Limitations.** Contrôle structurel, non sémantique (ne juge pas le contenu).
**Composants consommateurs.** Étage d'intégrité du pipeline ; en cible : contrôles
qualité amont d'un Workflow.
**Doctrines liées.** [[SCC-DOC-0016]], [[SCC-DOC-0014]].
**ADR liés.** Aucun à ce jour.
**Exemples d'utilisation.** Rejeter une source vide ; produire l'empreinte servant
de preuve de provenance.
