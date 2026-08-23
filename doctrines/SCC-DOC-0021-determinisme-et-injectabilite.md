# SCC-DOC-0021 — Déterminisme et injectabilité

| Champ | Valeur |
|-------|--------|
| **Identifiant** | SCC-DOC-0021 |
| **Statut** | Adoptée |
| **Version** | 1.0 |
| **Date** | 2026-07-06 |

## Objectif
Garantir que, à entrées égales, un composant produit des sorties égales.

## Justification
Le déterminisme rend les tests fiables, les résultats reproductibles et les
comportements explicables. Les sources d'indéterminisme (heure réelle, aléa)
doivent être **injectables** pour être maîtrisées.

## Règle
> Le temps (`Clock`) et la génération d'identifiants (`IdFactory`) sont toujours
> **injectables** : `SystemClock`/`UuidFactory` en production,
> `FixedClock`/`SequentialFactory` en test. Un composant n'appelle jamais
> directement `datetime.now()` ni un générateur aléatoire non maîtrisé.

## Exemples
- La Fondation fournit horloge et fabrique d'identifiants injectables ; MEMORY,
  KNOWLEDGE, REASONING les utilisent.
- Les tests passent une horloge fixe et une fabrique séquentielle → sorties stables.

## Contre-exemples
- Un `datetime.now()` en dur qui rend un test dépendant de l'heure.
- Un identifiant aléatoire non injectable empêchant l'assertion déterministe.

## Impacts
Tests fiables, reproductibilité, explicabilité. Contrepartie : passer horloge et
fabrique par injection plutôt qu'en accès direct.

## Composants concernés
Tous ; primitives dans `SCC_FOUNDATION`.

## ADR liés
Aucun à ce jour.

## Documents liés
`foundation/docs/CONVENTIONS.md`, [[SCC-DOC-0014]].
