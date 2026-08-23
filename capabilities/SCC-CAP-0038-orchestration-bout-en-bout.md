# SCC-CAP-0038 — Orchestration de bout en bout

| Champ | Valeur |
|-------|--------|
| **Identifiant** | SCC-CAP-0038 |
| **Catégorie** | F — Orchestration & Exécution |
| **Moteur(s) concerné(s)** | SCC_ORCHESTRATOR |
| **Niveau de maturité** | Stable (V1) |
| **Statut** | Disponible |
| **Version** | 1.0 |

**Objectif.** Enchaîner les cinq moteurs sur une source, de bout en bout.

**Description.** SCC exécute la chaîne complète `INGESTION → EXTRACTION → MEMORY →
KNOWLEDGE → REASONING` en process, sans modifier les moteurs, en faisant transiter
les fichiers de contrat dans un répertoire de travail isolé, et produit un rapport
final.

**Entrées.** Une source + une configuration.
**Sorties.** Tous les artefacts de contrat + un rapport d'orchestration.
**Contrats de données utilisés.** Toute la chaîne (`index.jsonl` → … → inférences).
**Prérequis.** Les cinq moteurs présents et importables ([[SCC-CAP-0039]]).
**Dépendances.** Familles A→E.
**Limitations.** Exécution déclenchée (pas d'automatisation continue) ; validation
mémoire automatique en démonstration (acte humain en production).
**Composants consommateurs.** Démonstration, intégration ; en cible : Workflows,
`08_API`.
**Doctrines liées.** [[SCC-DOC-0003]], [[SCC-DOC-0002]], [[SCC-DOC-0028]].
**ADR liés.** Aucun à ce jour.
**Exemples d'utilisation.** Réaliser un « tour de cerveau » complet sur un jeu de
démonstration.
