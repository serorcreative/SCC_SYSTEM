# SCC-DOC-0023 — Aucun secret en dépôt

| Champ | Valeur |
|-------|--------|
| **Identifiant** | SCC-DOC-0023 |
| **Statut** | Adoptée |
| **Version** | 1.0 |
| **Date** | 2026-07-06 |

## Objectif
Interdire tout secret et toute donnée sensible dans les dépôts et l'historique Git.

## Justification
Un secret committé est compromis pour toujours (l'historique Git est permanent).
La séparation stricte du code et des secrets est une exigence de sécurité non
négociable.

## Règle
> Aucune clé, aucun jeton, aucun identifiant, aucune donnée sensible n'est committé.
> Les secrets vivent **hors Git** (`00_SYSTEM/03_SECRETS/`, non versionné) ou dans un
> gestionnaire dédié. Chaque livraison vérifie l'absence de secret dans les fichiers
> stagés.

## Exemples
- Chaque dépôt V1 ne contient que du code, de la doc et de la configuration non
  sensible ; la revue vérifie « uniquement code/docs/config ».
- Les identifiants d'accès (GitHub, services) restent hors des dépôts.

## Contre-exemples
- Committer un fichier `.env` contenant un jeton.
- Coder une clé d'API en dur dans un module.

## Impacts
Sécurité, conformité, confiance. Contrepartie : mettre en place un stockage de
secrets hors Git et une vérification systématique avant commit.

## Composants concernés
Tous.

## ADR liés
Aucun à ce jour.

## Documents liés
`SCC_GOVERNANCE.md` §14, `SCC_REVIEW_CHECKLIST.md` §5, [[SCC-DOC-0022]].
