# SCC-CAP-0004 — Décompression d'archives

| Champ | Valeur |
|-------|--------|
| **Identifiant** | SCC-CAP-0004 |
| **Catégorie** | A — Acquisition & Perception |
| **Moteur(s) concerné(s)** | SCC_INGESTION |
| **Niveau de maturité** | Stable (V1) |
| **Statut** | Disponible |
| **Version** | 1.0 |

**Objectif.** Décompresser en toute sûreté les sources archivées.

**Description.** SCC détecte et décompresse zip, tar, tar.gz/bz2 et gzip, en se
prémunissant de la traversée de chemins (« zip slip »), et liste les fichiers
extraits.

**Entrées.** Un fichier archive + un répertoire de destination.
**Sorties.** La liste des fichiers extraits (dans un espace isolé).
**Contrats de données utilisés.** Fichiers extraits sur disque.
**Prérequis.** Archive lisible d'un format supporté.
**Dépendances.** Aucune (stdlib `zipfile`/`tarfile`/`gzip`).
**Limitations.** Formats stdlib uniquement ; pas de 7z/rar en V1.
**Composants consommateurs.** Étage RAW ; en cible : ingestion d'exports compressés.
**Doctrines liées.** [[SCC-DOC-0020]], [[SCC-DOC-0023]].
**ADR liés.** Aucun à ce jour.
**Exemples d'utilisation.** Décompresser un export zippé avant traitement, sans
risque d'écriture hors du répertoire cible.
