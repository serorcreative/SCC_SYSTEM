# SCC-DOC-0005 — Factorisation d'abord

| Champ | Valeur |
|-------|--------|
| **Identifiant** | SCC-DOC-0005 |
| **Statut** | Adoptée |
| **Version** | 1.0 |
| **Date** | 2026-07-06 |

## Objectif
Traiter la duplication comme une dette : la prévenir, la signaler, la résorber.

## Justification
Le code dupliqué diverge et multiplie les corrections. Repérer tôt un motif commun
et le factoriser maintient l'écosystème cohérent et réduit le coût de maintenance.

## Règle
> Toute duplication constatée est soit **factorisée immédiatement** si elle est
> dans le périmètre du chantier, soit **consignée** dans `FUTURE_REFACTORING.md`
> pour un chantier dédié. On ne laisse jamais une duplication silencieuse.

## Exemples
- `Report`/`Check`, l'horloge, `new_id` réinventés par plusieurs moteurs →
  consignés (RF-001…RF-003) pour mutualisation via la Fondation.

## Contre-exemples
- Copier-coller un utilitaire d'un module à l'autre sans note ni plan de
  mutualisation.

## Impacts
Cohérence, maintenance réduite. Contrepartie : vigilance constante et discipline
de consignation.

## Composants concernés
Tous.

## ADR liés
Aucun à ce jour.

## Documents liés
`FUTURE_REFACTORING.md`, `SCC_GOVERNANCE.md` §13, [[SCC-DOC-0012]].
