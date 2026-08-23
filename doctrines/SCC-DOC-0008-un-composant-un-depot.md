# SCC-DOC-0008 — Un composant = un dépôt

| Champ | Valeur |
|-------|--------|
| **Identifiant** | SCC-DOC-0008 |
| **Statut** | Adoptée |
| **Version** | 1.0 |
| **Date** | 2026-07-06 |

## Objectif
Isoler chaque composant dans son propre dépôt Git, versionné indépendamment.

## Justification
Un dépôt par composant permet des cycles de vie, des versions et des livraisons
indépendants, et renforce le découplage. Un mono-dépôt géant recréerait des
dépendances implicites et un couplage de fait.

## Règle
> Chaque composant SCC vit dans un dépôt Git **dédié et privé** (`SCC_<NOM>`),
> avec sa propre version, ses tests, sa documentation et ses releases.

## Exemples
- `SCC_FOUNDATION`, `SCC_INGESTION`, `SCC_EXTRACTION`, `SCC_MEMORY`,
  `SCC_KNOWLEDGE`, `SCC_REASONING`, `SCC_ORCHESTRATOR` — sept dépôts privés distincts.

## Contre-exemples
- Regrouper deux moteurs dans un même dépôt « pour simplifier ».
- Versionner ensemble des composants qui doivent évoluer séparément.

## Impacts
Versions et livraisons indépendantes, découplage renforcé. Contrepartie :
multiplication des dépôts (gérée par nommage et gouvernance uniformes).

## Composants concernés
Tous.

## ADR liés
Aucun à ce jour. *(Une éventuelle réévaluation multi-dépôts relèverait d'un ADR.)*

## Documents liés
`SCC_GOVERNANCE.md` §11–12, `SCC_ARCHITECTURE_MAP.md` §5, [[SCC-DOC-0018]].
