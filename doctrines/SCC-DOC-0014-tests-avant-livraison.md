# SCC-DOC-0014 — Tests avant livraison

| Champ | Valeur |
|-------|--------|
| **Identifiant** | SCC-DOC-0014 |
| **Statut** | Adoptée |
| **Version** | 1.0 |
| **Date** | 2026-07-06 |

## Objectif
Aucune livraison sans une couverture de tests complète et **tous verts**.

## Justification
Les tests sont la preuve exécutable qu'un composant fait ce qu'il prétend et ne
régresse pas. Sans eux, la confiance repose sur l'espoir. Ils rendent le système
modifiable sans peur.

## Règle
> Un composant n'est livré qu'avec des tests **unitaires, d'intégration et CLI**,
> **déterministes** (horloge/identifiants injectés), **isolés** (répertoires
> temporaires), **tous verts** et **sans régression**.

## Exemples
- Chaque moteur livre des tests verts (INGESTION 59, MEMORY 63, FOUNDATION 98…).
- L'orchestrateur teste la chaîne réelle de bout en bout.

## Contre-exemples
- Livrer avec des tests rouges « à corriger plus tard ».
- Des tests dépendant de l'heure réelle ou de l'aléa (non déterministes).
- Des tests qui polluent les dossiers du dépôt.

## Impacts
Non-régression, confiance, modifiabilité. Contrepartie : écrire et maintenir les
tests fait partie du coût du composant.

## Composants concernés
Tous.

## ADR liés
Aucun à ce jour.

## Documents liés
`SCC_GOVERNANCE.md` §15, `SCC_MODULE_TEMPLATE.md` §5, [[SCC-DOC-0021]].
