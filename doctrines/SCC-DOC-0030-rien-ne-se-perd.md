# SCC-DOC-0030 — Rien ne se perd

| Champ | Valeur |
|-------|--------|
| **Identifiant** | SCC-DOC-0030 |
| **Statut** | Adoptée |
| **Version** | 1.0 |
| **Date** | 2026-07-06 |

## Objectif
Ne jamais perdre une information, une idée ou une décision — même écartée.

## Justification
Un cerveau numérique se juge à ce qu'il **retient**. Une idée d'amélioration non
consignée, un actif non catalogué, une décision non tracée sont des pertes sèches.
Conserver plutôt que jeter est une posture fondatrice de SCC.

## Règle
> Toute information a une destination de conservation : une idée d'amélioration →
> `FUTURE_REFACTORING.md` ; une décision → un ADR ; un actif non exploitable
> immédiatement → un objet « catalogue » tracé ; un élément retiré → `99_ARCHIVES/`.
> On **archive**, on ne **supprime** pas.

## Exemples
- Les actifs binaires (image, audio, vidéo) sont ingérés en objets « catalogue »
  pointant vers la source, plutôt qu'ignorés.
- Les améliorations repérées sur des moteurs gelés → `FUTURE_REFACTORING.md`
  (RF-001…RF-009), aucune perdue.
- Un ADR rejeté reste en place ; un composant retiré part en archive avec sa raison.

## Contre-exemples
- Abandonner une idée d'amélioration sans la consigner.
- Supprimer un document obsolète au lieu de l'archiver.

## Impacts
Mémoire complète, réversibilité, capitalisation. Contrepartie : discipline de
consignation et gestion des archives.

## Composants concernés
Transverse ; `INGESTION` (catalogue), gouvernance (ADR, refactoring, archives).

## ADR liés
Aucun à ce jour.

## Documents liés
`FUTURE_REFACTORING.md`, `SCC_DECISION_RECORD.md`, `SCC_GOVERNANCE.md` §9,
[[SCC-DOC-0006]], [[SCC-DOC-0028]].
