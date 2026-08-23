# SCC-DOC-0009 — ADR obligatoire

| Champ | Valeur |
|-------|--------|
| **Identifiant** | SCC-DOC-0009 |
| **Statut** | Adoptée |
| **Version** | 1.0 |
| **Date** | 2026-07-06 |

## Objectif
Consigner toute décision d'architecture structurante dans un Architecture Decision
Record (ADR).

## Justification
Sans trace formelle, le « pourquoi » d'une décision se perd, et l'on défait plus
tard des choix pourtant fondés. L'ADR est la mémoire des décisions de SCC.

## Règle
> Toute décision **structurante** (rupture de contrat, version majeure, ajout ou
> retrait de composant, changement de convention, passage public) **doit** produire
> un ADR numéroté, selon `SCC_DECISION_RECORD.md`.

## Exemples
- Décider de passer un dépôt en public → ADR.
- Introduire une version de schéma majeure `2.0` → ADR + stratégie de migration.

## Contre-exemples
- Rompre un contrat de données « discrètement », sans ADR ni version.
- Changer une convention de nommage sans trace.

## Impacts
Mémoire décisionnelle, onboarding facilité, cohérence pluriannuelle. Contrepartie :
quelques minutes de rédaction par décision structurante (ratio très favorable).

## Composants concernés
Transverse (gouvernance).

## ADR liés
`ADR-0000` (méta-ADR d'adoption du processus — gabarit dans `SCC_DECISION_RECORD.md`).

## Documents liés
`SCC_DECISION_RECORD.md`, `SCC_GOVERNANCE.md` §16, [[SCC-DOC-0019]].
