# SCC-CAP-0003 — Copie RAW immuable & archivage

| Champ | Valeur |
|-------|--------|
| **Identifiant** | SCC-CAP-0003 |
| **Catégorie** | A — Acquisition & Perception |
| **Moteur(s) concerné(s)** | SCC_INGESTION |
| **Niveau de maturité** | Stable (V1) |
| **Statut** | Disponible |
| **Version** | 1.0 |

**Objectif.** Conserver une copie brute inaltérée de chaque source, puis l'archiver.

**Description.** SCC copie la source dans un espace RAW **sans jamais la modifier**,
et range la copie traitée dans une archive dédupliquée par empreinte — préservant le
lien à la source originelle.

**Entrées.** Une source validée.
**Sorties.** Une copie RAW + un artefact archivé (nommé par empreinte).
**Contrats de données utilisés.** `RawArtifact` (interne).
**Prérequis.** Intégrité contrôlée ([[SCC-CAP-0002]]).
**Dépendances.** Empreintes.
**Limitations.** Archivage local ; pas de politique de rétention avancée en V1.
**Composants consommateurs.** Étages RAW/archivage ; en cible : audit, reprise.
**Doctrines liées.** [[SCC-DOC-0016]], [[SCC-DOC-0030]], [[SCC-DOC-0006]].
**ADR liés.** Aucun à ce jour.
**Exemples d'utilisation.** Rejouer un traitement à partir de la copie RAW ;
retrouver l'original exact d'un objet cognitif.
