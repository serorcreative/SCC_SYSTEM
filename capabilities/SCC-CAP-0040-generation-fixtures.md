# SCC-CAP-0040 — Génération de fixtures de démonstration

| Champ | Valeur |
|-------|--------|
| **Identifiant** | SCC-CAP-0040 |
| **Catégorie** | F — Orchestration & Exécution |
| **Moteur(s) concerné(s)** | SCC_ORCHESTRATOR |
| **Niveau de maturité** | Stable (V1) |
| **Statut** | Disponible |
| **Version** | 1.0 |

**Objectif.** Produire une source de démonstration reproductible, sans donnée réelle.

**Description.** SCC génère à la volée des fichiers représentatifs (riches en
marqueurs) pour éprouver la chaîne complète — jamais de données réelles ni d'export
utilisateur.

**Entrées.** Un répertoire de destination.
**Sorties.** Des fichiers de démonstration.
**Contrats de données utilisés.** Fichiers sources générés.
**Prérequis.** Aucun.
**Dépendances.** Aucune.
**Limitations.** Contenu de démonstration, non représentatif d'un cas réel complexe.
**Composants consommateurs.** Démonstration, tests d'intégration ; en cible : bancs
d'essai de Workflows.
**Doctrines liées.** [[SCC-DOC-0022]], [[SCC-DOC-0021]].
**ADR liés.** Aucun à ce jour.
**Exemples d'utilisation.** Alimenter une démonstration de bout en bout sans toucher
aux sources réelles.
