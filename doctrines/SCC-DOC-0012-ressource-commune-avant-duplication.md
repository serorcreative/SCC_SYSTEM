# SCC-DOC-0012 — Ressource commune avant duplication

| Champ | Valeur |
|-------|--------|
| **Identifiant** | SCC-DOC-0012 |
| **Statut** | Adoptée |
| **Version** | 1.0 |
| **Date** | 2026-07-06 |

## Objectif
Toujours préférer une ressource commune réutilisable à une solution spécifique à
un seul composant.

## Justification
Une brique commune bien conçue sert tout l'écosystème et ne se corrige qu'une
fois. Multiplier des solutions locales pour le même besoin fragmente le système et
démultiplie la maintenance. C'est le corollaire actif de [[SCC-DOC-0005]].

## Règle
> Devant un besoin partagé, on crée (ou on utilise) une **ressource commune**
> (Fondation, utilitaire mutualisé) plutôt qu'une implémentation propre à un
> composant. La solution spécifique n'est admise que si le besoin est réellement
> singulier.

## Exemples
- Les objets fondamentaux (`SccObject`, `Report`, `Identifier`…) vivent dans la
  Fondation, pas dans chaque moteur.
- Une convention de nommage validée est centralisée et réutilisée.

## Contre-exemples
- Réimplémenter une empreinte ou une horloge dans un module alors que la Fondation
  en offre une.
- Créer un format ad hoc quand un contrat commun existe.

## Impacts
Cohérence, maintenance mutualisée, montée en qualité commune. Contrepartie :
concevoir la ressource commune avec soin (elle sert tout le monde).

## Composants concernés
Tous ; en premier lieu `SCC_FOUNDATION`.

## ADR liés
Aucun à ce jour.

## Documents liés
`SCC_GOVERNANCE.md` §13, [[SCC-DOC-0001]], [[SCC-DOC-0005]].
