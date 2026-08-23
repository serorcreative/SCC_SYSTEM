# SCC-DOC-0015 — Gouvernance avant extension

| Champ | Valeur |
|-------|--------|
| **Identifiant** | SCC-DOC-0015 |
| **Statut** | Adoptée |
| **Version** | 1.0 |
| **Date** | 2026-07-06 |

## Objectif
Poser les règles communes avant d'étendre l'écosystème.

## Justification
Étendre sans cadre produit de l'incohérence irréversible. Fixer d'abord la
gouvernance (release, template, revue, ADR, doctrines) garantit que chaque nouveau
composant naît conforme, plutôt que d'être « rattrapé » après coup.

## Règle
> On établit et met à jour la gouvernance **avant** d'ajouter de nouveaux
> composants. Tout nouveau composant se conforme au corpus de gouvernance en
> vigueur dès sa conception.

## Exemples
- La gouvernance (`SCC_GOVERNANCE`, release, template, revue, ADR) et ce corpus de
  doctrines ont été établis **avant** d'ouvrir les chantiers `08_API` ou BrainAI.

## Contre-exemples
- Construire cinq nouveaux modules puis tenter d'uniformiser rétroactivement.
- Étendre l'écosystème sans modèle de module ni checklist de revue.

## Impacts
Cohérence dès la naissance des composants, moins de dette. Contrepartie : un
investissement de gouvernance en amont des extensions.

## Composants concernés
Transverse ; tout futur composant.

## ADR liés
Aucun à ce jour.

## Documents liés
`SCC_GOVERNANCE.md`, `SCC_MODULE_TEMPLATE.md`, `SCC_REVIEW_CHECKLIST.md`.
