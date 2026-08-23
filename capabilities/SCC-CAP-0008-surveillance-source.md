# SCC-CAP-0008 — Surveillance de source

| Champ | Valeur |
|-------|--------|
| **Identifiant** | SCC-CAP-0008 |
| **Catégorie** | A — Acquisition & Perception |
| **Moteur(s) concerné(s)** | SCC_INGESTION |
| **Niveau de maturité** | Beta (V1, détection ponctuelle) |
| **Statut** | Disponible |
| **Version** | 1.0 |

**Objectif.** Détecter l'arrivée ou la modification de fichiers dans une zone source.

**Description.** SCC compare l'état courant d'une arborescence à un instantané
précédent et liste les fichiers apparus ou modifiés. L'infrastructure existe ;
l'automatisation continue (boucle/planification) reste une évolution.

**Entrées.** Une racine à surveiller + un instantané d'état.
**Sorties.** Une liste d'événements (créé/modifié).
**Contrats de données utilisés.** `WatchEvent` (interne) + état JSON.
**Prérequis.** Racine accessible.
**Dépendances.** Aucune.
**Limitations.** Détection **ponctuelle** (déclenchée) ; pas de surveillance
continue en V1.
**Composants consommateurs.** Déclenchement d'ingestion ; en cible : automatisation,
Agents planifiés, jobs ([[SCC-CAP-0048]]).
**Doctrines liées.** [[SCC-DOC-0026]], [[SCC-DOC-0004]].
**ADR liés.** Aucun à ce jour.
**Exemples d'utilisation.** Détecter un nouvel export déposé, puis lancer la chaîne
d'ingestion sur les nouveautés.
