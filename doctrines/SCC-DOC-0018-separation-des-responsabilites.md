# SCC-DOC-0018 — Séparation des responsabilités

| Champ | Valeur |
|-------|--------|
| **Identifiant** | SCC-DOC-0018 |
| **Statut** | Adoptée |
| **Version** | 1.0 |
| **Date** | 2026-07-06 |

## Objectif
Confier à chaque composant une responsabilité unique et clairement délimitée.

## Justification
Un composant qui fait une seule chose se comprend, se teste et se remplace
facilement. Le mélange de responsabilités crée des dépendances cachées et rend le
système fragile.

## Règle
> Un composant = une responsabilité. Les frontières sont explicites : ce qu'il
> fait, et surtout ce qu'il **ne fait pas** (non-périmètre). Les responsabilités ne
> se chevauchent pas entre composants.

## Exemples
- `MEMORY` **valide et historise** ; `KNOWLEDGE` **consolide et organise** — jamais
  l'inverse.
- `REASONING` **infère**, il ne **crée** pas de connaissance.

## Contre-exemples
- Un moteur d'extraction qui se mettrait à mémoriser et versionner.
- Deux composants revendiquant la même responsabilité.

## Impacts
Clarté, testabilité, remplaçabilité. Contrepartie : définir et tenir des frontières
strictes, y compris le non-périmètre.

## Composants concernés
Tous.

## ADR liés
Aucun à ce jour.

## Documents liés
`SCC_ARCHITECTURE_MAP.md` §3, [[SCC-DOC-0003]], [[SCC-DOC-0007]].
