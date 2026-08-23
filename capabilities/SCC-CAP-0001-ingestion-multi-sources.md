# SCC-CAP-0001 — Ingestion multi-sources

| Champ | Valeur |
|-------|--------|
| **Identifiant** | SCC-CAP-0001 |
| **Catégorie** | A — Acquisition & Perception |
| **Moteur(s) concerné(s)** | SCC_INGESTION |
| **Niveau de maturité** | Stable (V1) |
| **Statut** | Disponible |
| **Version** | 1.0 |

**Objectif.** Capter des sources hétérogènes via une interface de connecteur commune.

**Description.** SCC découvre et récupère des unités de contenu depuis des sources
variées (exports IA, documents, code, médias, e-mails…) à travers des connecteurs
partageant la même interface. La sélection est explicite ou auto-détectée par type.

**Entrées.** Un emplacement de source (répertoire/fichier) + un connecteur (explicite
ou auto-détecté).
**Sorties.** Des unités de source normalisées, prêtes pour le pipeline.
**Contrats de données utilisés.** `SourceItem` (interne INGESTION).
**Prérequis.** Source lisible ; connecteur adapté au type.
**Dépendances.** Aucune (socle stdlib).
**Limitations.** Connecteurs distants (API) en récupération locale (exports) en V1.
**Composants consommateurs.** Le pipeline d'ingestion ; en cible : Agents/Workflows
déclenchant l'ingestion.
**Doctrines liées.** [[SCC-DOC-0026]], [[SCC-DOC-0018]], [[SCC-DOC-0022]].
**ADR liés.** Aucun à ce jour.
**Exemples d'utilisation.** Ingérer un dossier Markdown ; ingérer un export
conversationnel ; brancher un nouveau connecteur sans toucher au pipeline.
