# SCC-DOC-0024 — Protocols plutôt qu'héritage

| Champ | Valeur |
|-------|--------|
| **Identifiant** | SCC-DOC-0024 |
| **Statut** | Adoptée |
| **Version** | 1.0 |
| **Date** | 2026-07-06 |

## Objectif
Prouver la conformité par typage structurel, sans imposer de hiérarchie de classes.

## Justification
L'héritage crée un couplage rigide et fragile entre le fournisseur du contrat et
ses adoptants. Les `Protocol` (PEP 544) permettent une conformité **par structure**
— un composant est conforme parce qu'il expose les bonnes méthodes — donc une
adoption **progressive** et sans dépendance dure.

## Règle
> La conformité à un contrat de la Fondation se démontre par `typing.Protocol`
> (typage structurel), pas par héritage. Un composant n'hérite pas d'une classe de
> la Fondation : il **expose** les méthodes attendues.

## Exemples
- `interfaces.py` définit `Store`, `Source`, `Engine`, `HasProvenance`… en `Protocol`.
- Un magasin conforme au `Protocol Store` l'est sans hériter d'aucune classe.

## Contre-exemples
- Obliger tout store à hériter d'une `BaseStore` de la Fondation.
- Une hiérarchie d'héritage profonde imposée aux moteurs.

## Impacts
Adoption progressive, découplage, migration douce ([[SCC-DOC-0011]]). Contrepartie :
raisonner en capacités exposées plutôt qu'en arbre de classes.

## Composants concernés
`SCC_FOUNDATION` (interfaces) ; tout composant en migration.

## ADR liés
Aucun à ce jour.

## Documents liés
`foundation/docs/INTERFACES.md`, `FOUNDATION_PRINCIPLES.md` (Art. 5),
[[SCC-DOC-0011]].
