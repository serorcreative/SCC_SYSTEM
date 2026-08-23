# SCC-DOC-0019 — Décisions immuables

| Champ | Valeur |
|-------|--------|
| **Identifiant** | SCC-DOC-0019 |
| **Statut** | Adoptée |
| **Version** | 1.0 |
| **Date** | 2026-07-06 |

## Objectif
Préserver l'intégrité de la mémoire décisionnelle : une décision actée ne se
réécrit pas.

## Justification
Réécrire une décision passée efface le raisonnement d'origine et brouille
l'historique. Comme pour les données ([[SCC-DOC-0006]]), on ne modifie pas le
passé : on décide à nouveau, en traçant le lien.

## Règle
> Le contenu décisionnel d'un ADR **accepté** est immuable. Un changement de fond
> ne modifie pas l'ADR : il crée un **nouvel** ADR qui **remplace** le précédent
> (`Remplacé par ADR-MMMM`). Un ADR rejeté conserve son numéro et sa trace.

## Exemples
- Réviser un choix d'architecture → ADR-0007 « Remplacé par ADR-0015 », les deux
  conservés.
- Un ADR rejeté reste en place pour mémoire ; son numéro n'est pas réattribué.

## Contre-exemples
- Éditer le fond d'un ADR accepté pour « corriger » la décision.
- Réutiliser le numéro d'un ADR rejeté.

## Impacts
Mémoire décisionnelle fiable, auditabilité. Contrepartie : accepter une légère
redondance (plusieurs ADR pour un même sujet dans le temps).

## Composants concernés
Transverse (ADR, gouvernance).

## ADR liés
Aucun à ce jour.

## Documents liés
`SCC_DECISION_RECORD.md` §3–4, `FOUNDATION_PRINCIPLES.md` (Art. 3),
[[SCC-DOC-0006]], [[SCC-DOC-0009]].
