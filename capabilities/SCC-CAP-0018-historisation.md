# SCC-CAP-0018 — Historisation

| Champ | Valeur |
|-------|--------|
| **Identifiant** | SCC-CAP-0018 |
| **Catégorie** | C — Mémoire & Persistance |
| **Moteur(s) concerné(s)** | SCC_MEMORY (et KNOWLEDGE) |
| **Niveau de maturité** | Stable (V1) |
| **Statut** | Disponible |
| **Version** | 1.0 |

**Objectif.** Consigner tous les événements survenus sur les objets (audit).

**Description.** SCC tient un journal append-only (JSONL) horodaté : création,
fusion, mise à jour, changement de statut, lien — de quoi reconstituer l'histoire
complète d'un objet.

**Entrées.** Des événements d'objet.
**Sorties.** Un journal d'historique (`history.jsonl`).
**Contrats de données utilisés.** Événements (cible Fondation : `Event`, [[SCC-CAP-0048]]).
**Prérequis.** Aucun.
**Dépendances.** Temps injectable.
**Limitations.** Journal fichier JSONL en V1.
**Composants consommateurs.** Audit, rapports ; en cible : traçabilité BrainAI.
**Doctrines liées.** [[SCC-DOC-0006]], [[SCC-DOC-0016]].
**ADR liés.** Aucun à ce jour.
**Exemples d'utilisation.** Retracer toutes les transitions de statut d'un objet.
