# SCC-DOC-0006 — Append Only

| Champ | Valeur |
|-------|--------|
| **Identifiant** | SCC-DOC-0006 |
| **Statut** | Adoptée |
| **Version** | 1.0 |
| **Date** | 2026-07-06 |

## Objectif
Ne jamais réécrire le passé : l'histoire, la provenance et les journaux ne font
que **s'enrichir**.

## Justification
Un système cognitif doit pouvoir répondre à « comment en est-on arrivé là ? ».
Effacer ou modifier une trace détruit cette capacité et la confiance dans le
système. On ajoute, on ne réécrit pas.

## Règle
> Provenance, historiques et journaux d'événements sont **append-only** : on y
> ajoute des entrées horodatées, on ne modifie ni ne supprime les précédentes.

## Exemples
- `MEMORY` et `KNOWLEDGE` tiennent un `history.jsonl` en ajout seul.
- `Provenance.add` refuse d'écraser ; il complète le lignage.
- Un ADR accepté n'est jamais réécrit — il est *remplacé* ([[SCC-DOC-0019]]).

## Contre-exemples
- Réécrire une entrée de provenance pour « corriger » une source.
- Purger un journal d'historique pour gagner de la place.

## Impacts
Traçabilité intégrale ([[SCC-DOC-0016]]), auditabilité. Contrepartie : croissance
des journaux (gérée par archivage, non par réécriture).

## Composants concernés
`MEMORY`, `KNOWLEDGE`, `SCC_FOUNDATION` (provenance, événements), ADR.

## ADR liés
Aucun à ce jour.

## Documents liés
`FOUNDATION_PRINCIPLES.md` (Art. 7), [[SCC-DOC-0016]], [[SCC-DOC-0019]].
