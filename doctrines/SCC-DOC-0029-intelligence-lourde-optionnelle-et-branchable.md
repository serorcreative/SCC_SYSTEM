# SCC-DOC-0029 — Intelligence lourde optionnelle et branchable

| Champ | Valeur |
|-------|--------|
| **Identifiant** | SCC-DOC-0029 |
| **Statut** | Adoptée |
| **Version** | 1.0 |
| **Date** | 2026-07-06 |

## Objectif
Garder le socle déterministe et sans dépendance, en branchant l'intelligence
lourde (LLM, embeddings, OCR, ASR) derrière des interfaces.

## Justification
Les briques lourdes évoluent vite, coûtent, introduisent de l'indéterminisme et des
dépendances. Les rendre **optionnelles et branchables** préserve un socle stable,
testable et pérenne, tout en permettant l'augmentation par BrainAI.

## Règle
> Le socle V1 est **symbolique, déterministe et sans LLM**. Toute intelligence
> lourde s'ajoute derrière une **interface** (ex. `Rule`, extracteur, recherche),
> comme dépendance **optionnelle isolée**, sans modifier le cœur. Elle reste
> soumise à la traçabilité ([[SCC-DOC-0016]]).

## Exemples
- REASONING V1 est symbolique ; une future règle LLM implémentera l'interface
  `Rule`, en portant `derivation` + `evidence`.
- Une recherche par embeddings se branchera derrière l'interface de recherche.

## Contre-exemples
- Rendre un moteur du socle dépendant d'un appel LLM pour fonctionner.
- Introduire une inférence LLM sans traçabilité de ses sources.

## Impacts
Socle pérenne, augmentation maîtrisée, base pour BrainAI. Contrepartie : concevoir
les bonnes interfaces d'extension et isoler les dépendances lourdes.

## Composants concernés
`REASONING`, `EXTRACTION`, `MEMORY` (recherche), futur BrainAI.

## ADR liés
Aucun à ce jour.

## Documents liés
`foundation/docs/INTERFACES.md`, `SCC_ARCHITECTURE_MAP.md` §10,
[[SCC-DOC-0020]], [[SCC-DOC-0026]], [[SCC-DOC-0016]].
