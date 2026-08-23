# SCC-DOC-0002 — Contrat de données

| Champ | Valeur |
|-------|--------|
| **Identifiant** | SCC-DOC-0002 |
| **Statut** | Adoptée |
| **Version** | 1.0 |
| **Date** | 2026-07-06 |

## Objectif
Faire communiquer les composants **uniquement par des formats de données stables
et documentés**, jamais par du code partagé.

## Justification
Un couplage par contrat de données permet à chaque composant d'évoluer, d'être
testé et remplacé indépendamment. C'est ce qui rend l'écosystème modulaire et
reprenable.

## Règle
> Un composant produit et consomme des **fichiers de contrat** (JSON / JSONL) au
> format documenté. Il ne connaît que le *format* de sortie de son amont, jamais
> son code. Chaque contrat est reconstruit par un `from_dict` **tolérant**.

## Exemples
- `INGESTION` → `index.jsonl` → `EXTRACTION` (via `IngestionRecord.from_dict`).
- `KNOWLEDGE` → `knowledge.json` + `graph.json` → `REASONING` (lecture seule).

## Contre-exemples
- `EXTRACTION` qui importerait `scc_ingestion` pour lire ses objets : **interdit**.
- Un format de sortie non documenté ou non versionné.

## Impacts
Découplage fort, testabilité, remplaçabilité. Contrepartie : discipline de
stabilité et de tolérance des formats.

## Composants concernés
Tous les moteurs et l'orchestrateur.

## ADR liés
Aucun à ce jour.

## Documents liés
`SCC_ARCHITECTURE_MAP.md` §4, `SCC_GOVERNANCE.md` §7, [[SCC-DOC-0003]].
