# SCC-DOC-0001 — Foundation First

| Champ | Valeur |
|-------|--------|
| **Identifiant** | SCC-DOC-0001 |
| **Statut** | Adoptée |
| **Version** | 1.0 |
| **Date** | 2026-07-06 |

## Objectif
Faire de la fondation le socle commun de tout l'écosystème : un **langage
universel** précède et gouverne les composants qui s'y appuient.

## Justification
Les cinq moteurs ont, isolément, réinventé les mêmes briques (rapport, horloge,
identifiants, empreintes, provenance…). Sans socle commun, ces réinventions
divergent et l'écosystème se fragmente. La fondation existe pour empêcher cette
entropie et durer des années.

## Règle
> La Fondation définit les contrats fondamentaux. Elle ne dépend d'aucun moteur ;
> les moteurs **peuvent** en dépendre. Tout nouveau composant s'appuie sur la
> Fondation plutôt que de réinventer ses primitives.

## Exemples
- `SccObject`, `Identifier`, `Report`, `Status` vivent dans `SCC_FOUNDATION` et
  sont réutilisables par tous.
- Un nouveau module utilise `scc_foundation.timeutil` au lieu de recoder une horloge.

## Contre-exemples
- Un module qui redéfinit son propre `Report`/`Check` alors que la Fondation en
  fournit un (à consigner dans `FUTURE_REFACTORING.md`).
- La Fondation qui importerait un moteur : **interdit** (inversion de dépendance).

## Impacts
Cohérence pluriannuelle, fin de la duplication, base commune pour BrainAI.
Contrepartie : discipline d'adoption et immuabilité des contrats.

## Composants concernés
Tous — en premier lieu `SCC_FOUNDATION`.

## ADR liés
Aucun à ce jour (voir `SCC_DECISION_RECORD.md`).

## Documents liés
`FOUNDATION_PRINCIPLES.md` (Art. 1 & 2), `SCC_GOVERNANCE.md`, `foundation/docs/ARCHITECTURE.md`.
