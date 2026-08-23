# SCC-DOC-0022 — Fixtures uniquement (jamais de données réelles)

| Champ | Valeur |
|-------|--------|
| **Identifiant** | SCC-DOC-0022 |
| **Statut** | Adoptée |
| **Version** | 1.0 |
| **Date** | 2026-07-06 |

## Objectif
Ne jamais utiliser de données réelles pour développer, tester ou démontrer.

## Justification
Les données réelles (exports OpenAI, sources utilisateur) sont sensibles,
non reproductibles et hors périmètre. S'appuyer sur des **fixtures** générées
protège la confidentialité, garantit la reproductibilité et découple les tests des
contenus réels.

## Règle
> Tout développement, test ou démonstration s'appuie exclusivement sur des
> **fixtures** générées à la volée. Aucune donnée réelle ni export utilisateur
> n'est lu, traité, committé ou embarqué.

## Exemples
- L'orchestrateur génère une source Markdown de démonstration ; il ne touche pas
  `02_RAW_SOURCES`.
- Les tests des moteurs construisent leurs propres jeux de données temporaires.

## Contre-exemples
- Faire tourner un test sur un export ChatGPT réel.
- Committer un échantillon de données utilisateur comme fixture.

## Impacts
Confidentialité, reproductibilité, sécurité ([[SCC-DOC-0023]]). Contrepartie :
concevoir des fixtures représentatives.

## Composants concernés
Tous ; l'orchestrateur en particulier.

## ADR liés
Aucun à ce jour.

## Documents liés
`SCC_GOVERNANCE.md` §14, [[SCC-DOC-0023]], [[SCC-DOC-0021]].
