# SCC-DOC-0025 — Tolérance en lecture, rigueur en écriture

| Champ | Valeur |
|-------|--------|
| **Identifiant** | SCC-DOC-0025 |
| **Statut** | Adoptée |
| **Version** | 1.0 |
| **Date** | 2026-07-06 |

## Objectif
Absorber les variations de format en lecture tout en produisant un contrat
canonique en écriture (principe de robustesse).

## Justification
Être **tolérant en lecture** permet d'accepter les évolutions mineures et les
schémas voisins sans casser ; être **rigoureux en écriture** garantit que la sortie
reste un contrat propre et prévisible. C'est ce qui rend les contrats à la fois
évolutifs et fiables.

## Règle
> Les `from_dict` sont **tolérants** : champs absents comblés par des défauts,
> champs inconnus ignorés, alias de champs acceptés. Les `to_dict` sont
> **canoniques** : format complet, stable et documenté.

## Exemples
- `MemoryRecord.from_dict` accepte les alias (`sources`/`provenance`,
  `links`/`relations`) ; `to_dict` produit le format canonique.
- `SccObject.from_legacy` absorbe les schémas des moteurs sans les modifier.

## Contre-exemples
- Un `from_dict` qui lève sur un champ inconnu ou manquant.
- Un `to_dict` au format instable ou partiel selon les cas.

## Impacts
Contrats évolutifs **et** fiables, migrations douces. Contrepartie : écrire des
lecteurs défensifs et des écrivains disciplinés.

## Composants concernés
Tous ; primitives de sérialisation dans `SCC_FOUNDATION`.

## ADR liés
Aucun à ce jour.

## Documents liés
`foundation/docs/ARCHITECTURE.md`, [[SCC-DOC-0002]], [[SCC-DOC-0010]].
