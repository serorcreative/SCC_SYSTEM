# SCC-DOC-0020 — Sans dépendance externe

| Champ | Valeur |
|-------|--------|
| **Identifiant** | SCC-DOC-0020 |
| **Statut** | Adoptée |
| **Version** | 1.0 |
| **Date** | 2026-07-06 |

## Objectif
Construire le socle de chaque composant sur la seule bibliothèque standard Python.

## Justification
Chaque dépendance externe est une dette future : ruptures d'API, failles,
abandons, incompatibilités. Un socle sans dépendance maximise la pérennité et la
reproductibilité — un composant reste exécutable des années plus tard, tel quel.

## Règle
> Le socle d'un composant ne dépend d'**aucun** paquet externe (bibliothèque
> standard uniquement). Une brique lourde (OCR, LLM, embeddings…) est **optionnelle**
> et **isolée derrière une interface**, jamais imposée au cœur.

## Exemples
- Les sept composants V1 tournent sans aucune dépendance PyPI.
- L'inférence LLM se branchera derrière l'interface `Rule`, sans alourdir le socle.

## Contre-exemples
- Ajouter une bibliothèque tierce au cœur d'un moteur pour un confort mineur.
- Rendre un composant inexécutable sans un service externe.

## Impacts
Pérennité, reproductibilité, sécurité. Contrepartie : parfois réimplémenter une
commodité, et brancher les briques lourdes via une interface.

## Composants concernés
Tous.

## ADR liés
Aucun à ce jour.

## Documents liés
`SCC_GOVERNANCE.md` §13, [[SCC-DOC-0029]], [[SCC-DOC-0026]].
