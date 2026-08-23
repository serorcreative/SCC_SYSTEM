# SCC-CAP-0017 — Versionnement

| Champ | Valeur |
|-------|--------|
| **Identifiant** | SCC-CAP-0017 |
| **Catégorie** | C — Mémoire & Persistance |
| **Moteur(s) concerné(s)** | SCC_MEMORY (et KNOWLEDGE) |
| **Niveau de maturité** | Stable (V1) |
| **Statut** | Disponible |
| **Version** | 1.0 |

**Objectif.** Suivre l'évolution du contenu d'un objet par des révisions successives.

**Description.** Toute modification de contenu recalcule l'empreinte, incrémente la
version et consigne une révision. Les enrichissements sans changement de contenu ne
versionnent pas.

**Entrées.** Un objet + un nouveau contenu.
**Sorties.** Objet versionné + historique de révisions.
**Contrats de données utilisés.** Champs `version`, `revisions`, `checksum`.
**Prérequis.** Objet existant.
**Dépendances.** Empreintes.
**Limitations.** Version = évolution du contenu (pas des métadonnées seules).
**Composants consommateurs.** Mémoire, connaissance ; en cible : audit d'évolution.
**Doctrines liées.** [[SCC-DOC-0017]], [[SCC-DOC-0006]].
**ADR liés.** Aucun à ce jour.
**Exemples d'utilisation.** Réviser une décision et conserver l'historique de ses
formulations.
