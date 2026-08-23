# SCC-CAP-0039 — Bootstrap dynamique de composants

| Champ | Valeur |
|-------|--------|
| **Identifiant** | SCC-CAP-0039 |
| **Catégorie** | F — Orchestration & Exécution |
| **Moteur(s) concerné(s)** | SCC_ORCHESTRATOR |
| **Niveau de maturité** | Stable (V1) |
| **Statut** | Disponible |
| **Version** | 1.0 |

**Objectif.** Localiser et charger dynamiquement les façades des moteurs, sans
couplage de paquet.

**Description.** SCC repère les `src/` des moteurs, les rend importables et charge
leurs façades par nom — les paquets portant des noms distincts, ils coexistent sans
collision. Le couplage reste dynamique et contrôlé.

**Entrées.** Une racine de moteurs (`engines_root`).
**Sorties.** Un ensemble de façades prêtes à l'emploi.
**Contrats de données utilisés.** Aucun (import de code contrôlé).
**Prérequis.** Moteurs présents sur disque.
**Dépendances.** Aucune.
**Limitations.** Chargement local par chemin ; pas de résolution réseau/paquet.
**Composants consommateurs.** Orchestration ; en cible : tout exécuteur de chaîne.
**Doctrines liées.** [[SCC-DOC-0003]], [[SCC-DOC-0008]].
**ADR liés.** Aucun à ce jour.
**Exemples d'utilisation.** Vérifier la présence des cinq moteurs puis les chaîner.
