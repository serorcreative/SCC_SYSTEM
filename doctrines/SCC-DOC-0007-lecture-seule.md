# SCC-DOC-0007 — Lecture seule

| Champ | Valeur |
|-------|--------|
| **Identifiant** | SCC-DOC-0007 |
| **Statut** | Adoptée |
| **Version** | 1.0 |
| **Date** | 2026-07-06 |

## Objectif
Un composant consommateur ne modifie jamais la source qu'il lit.

## Justification
Séparer lecture et écriture protège l'intégrité des données amont et clarifie les
responsabilités. Un composant qui infère ou analyse ne doit pas altérer ce dont il
part, sous peine de boucles et de corruptions.

## Règle
> Un composant qui consomme les sorties d'un autre les lit **en lecture seule** et
> écrit ses propres résultats dans ses propres emplacements. Il ne réécrit jamais
> la source.

## Exemples
- `REASONING` lit `knowledge.json` + `graph.json` sans jamais les modifier ; il
  écrit inférences et rapports dans ses répertoires.
- L'orchestrateur ne modifie aucun moteur ; il fait transiter des fichiers.

## Contre-exemples
- `REASONING` qui écrirait une nouvelle relation dans `knowledge.json`
  (création de connaissance) : **interdit** — c'est le rôle de `KNOWLEDGE`.
- Un consommateur qui « corrige » la mémoire qu'il lit.

## Impacts
Intégrité des données, responsabilités nettes ([[SCC-DOC-0018]]). Contrepartie :
une évolution de la source passe par le composant qui en est propriétaire.

## Composants concernés
`REASONING`, `ORCHESTRATOR`, tout futur consommateur.

## ADR liés
Aucun à ce jour.

## Documents liés
`SCC_ARCHITECTURE_MAP.md` §3 (REASONING), [[SCC-DOC-0018]].
