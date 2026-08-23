# SCC-DOC-0028 — Gel des composants stables

| Champ | Valeur |
|-------|--------|
| **Identifiant** | SCC-DOC-0028 |
| **Statut** | Adoptée |
| **Version** | 1.0 |
| **Date** | 2026-07-06 |

## Objectif
Protéger un composant devenu stable contre les modifications opportunistes.

## Justification
Un composant validé, testé et documenté constitue une base fiable pour les autres.
Le modifier « en passant » réintroduit du risque et des régressions. La stabilité
se protège activement.

## Règle
> Un composant au statut **Stable** est **gelé** : il n'est modifié que pour un
> **bug critique** (correctif de version) ou dans un **chantier de migration
> dédié**. Toute autre évolution attend un chantier explicite.

## Exemples
- Pendant la construction de la Fondation, les cinq moteurs et l'orchestrateur
  sont restés **intacts** (vérifié : aucun fichier modifié).
- Une amélioration repérée sur un moteur gelé est consignée dans
  `FUTURE_REFACTORING.md`, pas appliquée.

## Contre-exemples
- « Tant que j'y suis » : modifier un moteur gelé pendant un autre chantier.
- Corriger un défaut mineur d'un composant stable hors chantier dédié.

## Impacts
Fiabilité des bases, non-régression, chantiers cadrés. Contrepartie : différer des
améliorations non critiques (traçées pour ne pas les perdre — [[SCC-DOC-0030]]).

## Composants concernés
Tous les composants au statut Stable.

## ADR liés
Aucun à ce jour.

## Documents liés
`SCC_RELEASE_PROCESS.md` §5, `FUTURE_REFACTORING.md`, [[SCC-DOC-0011]], [[SCC-DOC-0030]].
