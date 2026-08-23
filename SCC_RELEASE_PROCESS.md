# SCC — Processus de release

> Réf. chantier : `SCC-CORE-GOV-001`. Emplacement : `01_CCSC/00_SYSTEM/`.
> Version : 1.0 — 2026-07-06. Complète [`SCC_GOVERNANCE.md`](SCC_GOVERNANCE.md) §5–6.

Ce document définit les **cinq étapes de maturité** d'un composant SCC et les
**critères de passage** (gates) entre chaque étape. Aucune étape ne se saute : la
maturité se gagne, elle ne se déclare pas.

---

## Vue d'ensemble

```
Prototype ──▶ Alpha ──▶ Beta ──▶ Release Candidate ──▶ Stable
  0.0.x       0.x.0     0.x.0        X.0.0-rc.N          X.0.0
```

| Étape | Version | Contrats | Public visé |
|-------|---------|----------|-------------|
| Prototype | `0.0.x` | instables | exploration interne |
| Alpha | `0.x.0` | provisoires | intégration interne |
| Beta | `0.x.0` | quasi figés | validation étendue |
| Release Candidate | `X.0.0-rc.N` | figés | pré-production |
| Stable | `X.0.0` | figés & versionnés | production / gelé |

---

## 1. Prototype (`0.0.x`)

**But** : explorer une idée, éprouver une architecture.

- Contrats de données **non garantis**, susceptibles de changer à tout moment.
- Tests : au moins un « chemin heureux » démontrable.
- Documentation : un `README` minimal (intention + usage).
- Pas de dépôt public ; pas d'engagement de compatibilité.

**Gate → Alpha** : l'architecture cible est arrêtée ; les objets/contrats
principaux sont identifiés ; la faisabilité est prouvée.

## 2. Alpha (`0.x.0`)

**But** : construire la fondation fonctionnelle du composant.

- Contrats de données **définis mais provisoires** (peuvent encore évoluer).
- Façade et/ou CLI présentes ; responsabilités séparées en modules.
- Tests unitaires sur les briques principales ; **tous verts**.
- Documentation : `README` + `docs/ARCHITECTURE.md`.
- Sans dépendance externe (ou dépendances lourdes isolées et documentées).

**Gate → Beta** : périmètre fonctionnel complet ; contrats de sortie **stabilisés** ;
couverture de tests significative (unitaires + un test d'intégration).

## 3. Beta (`0.x.0`)

**But** : durcir, couvrir, documenter.

- Contrats **quasi figés** : plus de changement de champ sans raison forte + note.
- Tests **unitaires et d'intégration** complets ; déterministes ; **tous verts** ;
  aucune régression ; aucune pollution runtime.
- Documentation **complète** (architecture, contrats, extensions).
- Revue partielle via [`SCC_REVIEW_CHECKLIST.md`](SCC_REVIEW_CHECKLIST.md).
- Compatibilité déclarée (`schema_version` estampillée sur les sorties).

**Gate → RC** : checklist de revue satisfaite sur tous les axes ; aucun défaut
bloquant connu ; contrats **figés** ; documentation validée.

## 4. Release Candidate (`X.0.0-rc.N`)

**But** : candidat à la production, en attente de confirmation.

- **Gel des contrats** : plus aucun changement, hors correction de bug bloquant.
- Uniquement des correctifs (`fix`) ; toute nouvelle fonctionnalité repart en Beta.
- Revue **complète** signée ; sécurité vérifiée (aucun secret, aucune donnée réelle).
- Dépôt privé créé et poussé ; tag `X.0.0-rc.N`.
- Chaque itération non validée incrémente `N`.

**Gate → Stable** : zéro défaut bloquant sur une période d'observation ; validation
de l'architecte principal ; ADR si la promotion emporte un engagement structurant.

## 5. Stable (`X.0.0`)

**But** : version de production, engagement de compatibilité.

- Contrats **figés et versionnés** ; compatibilité garantie au sein du majeur `X`.
- Le composant est **gelé** : modifié uniquement pour un **bug critique** (→
  `X.0.1`) ou via un **chantier de migration dédié**.
- Documentation, tests et rapport de livraison complets et archivés.
- Tag `X.0.0` ; entrée au changelog (`00_SYSTEM/11_CHANGELOG/`).

**Après Stable** : les évolutions suivent le versionnement (§6 de la gouvernance) —
`X.0.1` (correctif), `X.1.0` (ajout rétrocompatible), `Y.0.0` (rupture + nouveau
schéma + ADR). La dépréciation suit §9 de la gouvernance.

---

## Correspondance avec l'existant

Les composants V1 actuels (FOUNDATION, INGESTION, EXTRACTION, MEMORY, KNOWLEDGE,
REASONING, ORCHESTRATOR) sont livrés testés, documentés, versionnés et poussés :
au regard de ce processus, ils sont au niveau **Stable `1.0.0`** de fait, et
**gelés** conformément à la gouvernance.

## Règle d'or

> On ne promeut jamais une étape pour « avancer plus vite ». Chaque gate est une
> **dette évitée**. Une release trop tôt promue coûte toujours plus cher que la
> patience.
