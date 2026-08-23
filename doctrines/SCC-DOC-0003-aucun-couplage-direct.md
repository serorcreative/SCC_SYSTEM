# SCC-DOC-0003 — Aucun couplage direct

| Champ | Valeur |
|-------|--------|
| **Identifiant** | SCC-DOC-0003 |
| **Statut** | Adoptée |
| **Version** | 1.0 |
| **Date** | 2026-07-06 |

## Objectif
Interdire tout import croisé entre moteurs, afin que chacun reste indépendant.

## Justification
Un import direct crée une dépendance dure : une évolution d'un moteur casse
l'autre, les versions se contaminent, la modularité meurt. Le couplage passe
exclusivement par les données ([[SCC-DOC-0002]]).

## Règle
> Aucun moteur n'importe le code d'un autre moteur. La seule communication permise
> est le passage de fichiers de contrat. L'orchestrateur lui-même charge les
> façades **dynamiquement**, sans dépendance de paquet.

## Exemples
- L'orchestrateur ajoute les `src/` au `sys.path` et importe les façades par nom,
  chaque paquet portant un nom distinct (`scc_ingestion`, `scc_memory`, …).

## Contre-exemples
- `from scc_memory.engine import MemoryEngine` dans `scc_knowledge` : **interdit**.
- Une fonction utilitaire partagée copiée d'un moteur à l'autre par import direct
  (à mutualiser via la Fondation — [[SCC-DOC-0012]]).

## Impacts
Indépendance des dépôts, évolutions non contaminantes. Contrepartie : passer par
des contrats de données même quand un import « serait plus simple ».

## Composants concernés
Tous les moteurs ; l'orchestrateur (couplage dynamique contrôlé).

## ADR liés
Aucun à ce jour.

## Documents liés
`SCC_ARCHITECTURE_MAP.md` §6, [[SCC-DOC-0002]], [[SCC-DOC-0008]].
