# SCC-DOC-0010 — Compatibilité ascendante

| Champ | Valeur |
|-------|--------|
| **Identifiant** | SCC-DOC-0010 |
| **Statut** | Adoptée |
| **Version** | 1.0 |
| **Date** | 2026-07-06 |

## Objectif
Garantir qu'une évolution ne casse pas les consommateurs existants.

## Justification
Des composants et des années dépendent des contrats publiés. Préserver la
compatibilité protège cet investissement et permet à l'écosystème de croître sans
se figer ni se briser.

## Règle
> Au sein d'un même **majeur**, les évolutions sont rétrocompatibles : un
> consommateur écrit pour `x.m` accepte toute version `x.m'` avec `m' ≥ m`. Un
> document porte sa `schema_version` ; le consommateur vérifie la compatibilité
> à la frontière.

## Exemples
- Ajouter un champ optionnel à `SccObject` → mineur, rétrocompatible.
- `is_compatible("1.2", "1.0")` est vrai ; `is_compatible("2.0", "1.0")` est faux.

## Contre-exemples
- Renommer un champ existant sans changer de majeur.
- Consommer des données sans vérifier leur `schema_version`.

## Impacts
Évolutivité sûre, détection explicite des incompatibilités. Contrepartie :
discipline d'estampillage et de vérification aux frontières.

## Composants concernés
`SCC_FOUNDATION` (compatibilité), tous les producteurs/consommateurs de contrats.

## ADR liés
Aucun à ce jour.

## Documents liés
`foundation/docs/COMPATIBILITY.md`, `SCC_GOVERNANCE.md` §7, [[SCC-DOC-0017]].
