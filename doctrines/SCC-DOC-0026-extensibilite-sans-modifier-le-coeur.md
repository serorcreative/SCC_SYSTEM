# SCC-DOC-0026 — Extensibilité sans modification du cœur

| Champ | Valeur |
|-------|--------|
| **Identifiant** | SCC-DOC-0026 |
| **Statut** | Adoptée |
| **Version** | 1.0 |
| **Date** | 2026-07-06 |

## Objectif
Permettre d'étendre un composant par ajout, sans modifier son cœur (principe
ouvert-fermé).

## Justification
Modifier le cœur pour chaque extension le fragilise et multiplie les régressions.
Fournir des **points d'extension** (registres, interfaces, règles) permet d'ajouter
des capacités sans toucher au code éprouvé.

## Règle
> Un composant s'étend par **enregistrement** (registre) ou par **implémentation
> d'une interface**, jamais par modification de son cœur. Ajouter une capacité
> n'exige pas de rouvrir le noyau.

## Exemples
- INGESTION : nouveaux connecteurs via le registre ; EXTRACTION : nouveaux
  extracteurs via le registre.
- REASONING : nouvelles règles via l'interface `Rule` (dont, à terme, une règle LLM).
- La Fondation : vocabulaires étendus via `Registry`.

## Contre-exemples
- Éditer le pipeline central pour brancher une nouvelle source.
- Ajouter un `if type == …` dans le cœur pour chaque nouveau cas.

## Impacts
Stabilité du noyau, extensions sûres, [[SCC-DOC-0029]] rendue possible.
Contrepartie : concevoir dès le départ les bons points d'extension.

## Composants concernés
Tous ; `SCC_FOUNDATION` (registres, interfaces).

## ADR liés
Aucun à ce jour.

## Documents liés
`*/docs/EXTENSIONS.md`, [[SCC-DOC-0024]], [[SCC-DOC-0029]].
