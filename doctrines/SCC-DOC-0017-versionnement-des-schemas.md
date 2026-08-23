# SCC-DOC-0017 — Versionnement des schémas

| Champ | Valeur |
|-------|--------|
| **Identifiant** | SCC-DOC-0017 |
| **Statut** | Adoptée |
| **Version** | 1.0 |
| **Date** | 2026-07-06 |

## Objectif
Rendre chaque contrat explicitement versionné, pour maîtriser son évolution.

## Justification
Un format qui change sans version casse silencieusement ses consommateurs. Attacher
une version de schéma à chaque contrat transforme toute incompatibilité en un fait
**explicite et détectable**.

## Règle
> Tout document de contrat porte une `schema_version` au format `MAJEUR.MINEUR`.
> Un ajout rétrocompatible incrémente le **mineur** ; une rupture incrémente le
> **majeur** et exige un ADR ([[SCC-DOC-0009]]) et une stratégie de migration.

## Exemples
- `SccObject.to_dict()` inclut `schema_version` (`1.0`).
- Passer de `1.x` à `2.0` = rupture assumée, planifiée, documentée.

## Contre-exemples
- Changer la sémantique d'un champ sans toucher la version.
- Produire un contrat sans `schema_version`.

## Impacts
Évolution maîtrisée, incompatibilités détectables. Contrepartie : discipline
d'estampillage et de gestion des versions.

## Composants concernés
`SCC_FOUNDATION` ; tout producteur de contrat.

## ADR liés
Aucun à ce jour.

## Documents liés
`foundation/docs/COMPATIBILITY.md`, `FOUNDATION_PRINCIPLES.md` (Art. 9),
[[SCC-DOC-0010]].
