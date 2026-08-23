# SCC-DOC-0011 — Migration progressive

| Champ | Valeur |
|-------|--------|
| **Identifiant** | SCC-DOC-0011 |
| **Statut** | Adoptée |
| **Version** | 1.0 |
| **Date** | 2026-07-06 |

## Objectif
Faire évoluer un composant existant par petits pas rétrocompatibles, jamais par
réécriture brutale.

## Justification
Une migration « big bang » concentre les risques et casse l'existant. Des étapes
petites, testées et réversibles maintiennent le système fonctionnel pendant sa
transformation.

## Règle
> Un composant gelé migre uniquement dans un **chantier dédié**, par étapes
> rétrocompatibles, chacune testée et versionnée. Le pont `SccObject.from_legacy`
> est le point d'entrée canonique de toute migration vers la Fondation.

## Exemples
- Remplacer d'abord les primitives partagées (rapport, temps, id), puis les
  objets-valeur, enfin l'objet pivot — un pas à la fois.
- Absorber un objet moteur via `from_legacy` sans modifier le moteur.

## Contre-exemples
- Réécrire un moteur entier d'un bloc « pour tout mettre à jour ».
- Migrer plusieurs contrats à la fois sans étape testée intermédiaire.

## Impacts
Risque maîtrisé, système toujours fonctionnel. Contrepartie : migrations plus
lentes mais sûres.

## Composants concernés
Tous les moteurs (lors de futurs chantiers de migration).

## ADR liés
Aucun à ce jour.

## Documents liés
`foundation/docs/MIGRATION.md`, `FUTURE_REFACTORING.md`, [[SCC-DOC-0010]].
