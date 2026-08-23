# SCC-CAP-0005 — Inventaire de source

| Champ | Valeur |
|-------|--------|
| **Identifiant** | SCC-CAP-0005 |
| **Catégorie** | A — Acquisition & Perception |
| **Moteur(s) concerné(s)** | SCC_INGESTION |
| **Niveau de maturité** | Stable (V1) |
| **Statut** | Disponible |
| **Version** | 1.0 |

**Objectif.** Dresser l'inventaire traçable d'un ensemble de fichiers.

**Description.** SCC parcourt récursivement une source et produit une liste
d'entrées (chemin relatif, taille, empreinte, date de modification), exploitable
pour la traçabilité et la détection de doublons.

**Entrées.** Un répertoire ou un fichier.
**Sorties.** Une liste d'entrées d'inventaire.
**Contrats de données utilisés.** `InventoryEntry` (interne).
**Prérequis.** Source accessible.
**Dépendances.** Empreintes.
**Limitations.** Métadonnées de système de fichiers uniquement (pas d'analyse de
contenu).
**Composants consommateurs.** Traçabilité amont ; en cible : audit d'un lot ingéré.
**Doctrines liées.** [[SCC-DOC-0016]], [[SCC-DOC-0030]].
**ADR liés.** Aucun à ce jour.
**Exemples d'utilisation.** Comparer deux exports par empreinte ; documenter le
contenu exact d'un lot avant ingestion.
