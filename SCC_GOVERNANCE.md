# SCC — Gouvernance officielle

> Document de référence de la gouvernance de **Seror Créative Core (SCC)**.
> Réf. chantier : `SCC-CORE-GOV-001`. Emplacement : `01_CCSC/00_SYSTEM/`.
> Version : 1.0 — 2026-07-06.

Ce document est la **loi organique** de SCC : il définit comment l'écosystème se
construit, évolue, se versionne, se documente, se teste et se valide. Il complète —
sans les répéter — la **Constitution** ([`FOUNDATION_PRINCIPLES.md`](FOUNDATION_PRINCIPLES.md))
et la **carte d'architecture** ([`SCC_ARCHITECTURE_MAP.md`](SCC_ARCHITECTURE_MAP.md)).

En cas de conflit d'interprétation : la **Constitution** prime sur la gouvernance,
la gouvernance prime sur les pratiques individuelles.

---

## 1. Vision

SCC est un **cerveau numérique** : il transforme des sources hétérogènes en
connaissance exploitable et raisonnée, à travers une chaîne de composants
**indépendants**, reliés **uniquement par contrats de données**, conçus pour
**durer des années** et servir de socle à l'écosystème Seror Créative et à
BrainAI.

## 2. Objectifs

1. **Pérennité** — un système compréhensible et reconstructible dans cinq ans.
2. **Cohérence** — un langage universel commun (la Fondation) et des conventions
   uniformes.
3. **Découplage** — des composants remplaçables indépendamment, sans effet de bord.
4. **Traçabilité** — rien n'est affirmé sans être remontable à sa source.
5. **Qualité vérifiable** — tout est testé, documenté, versionné, revu.
6. **Évolutivité maîtrisée** — on ajoute sans casser ; on rompt seulement de façon
   explicite et versionnée.

## 3. Principes fondateurs

Les neuf articles de la Constitution s'appliquent intégralement (voir
[`FOUNDATION_PRINCIPLES.md`](FOUNDATION_PRINCIPLES.md)). En résumé opérationnel :

- un composant = une responsabilité = un dépôt ;
- couplage faible par contrats de données (jamais d'import croisé entre moteurs) ;
- socle sans dépendance externe ; briques lourdes derrière une interface ;
- Protocols plutôt qu'héritage ; compatibilité plutôt que réécriture ;
- ressource commune réutilisable **toujours préférée** à une solution spécifique.

## 4. Responsabilités (rôles)

| Rôle | Mission |
|------|---------|
| **Architecte principal** | garantit la cohérence globale, arbitre les décisions structurantes, tient à jour la gouvernance et la carte d'architecture. |
| **Gardien de la Fondation** | protège l'immuabilité des contrats ; valide toute évolution du schéma ; refuse les ruptures non versionnées. |
| **Mainteneur de module** | responsable d'un composant : code, tests, docs, releases, rétrocompatibilité. |
| **Revieweur** | applique [`SCC_REVIEW_CHECKLIST.md`](SCC_REVIEW_CHECKLIST.md) avant toute livraison. |

Un même intervenant peut cumuler plusieurs rôles ; les responsabilités, elles,
restent distinctes.

## 5. Cycle de vie d'un module

```
Idée → Prototype → Alpha → Beta → Release Candidate → Stable
                                                        │
                                          Maintenance ──┤
                                                        ▼
                                        Deprecated → Archived
```

Les critères de passage entre étapes de maturité sont définis dans
[`SCC_RELEASE_PROCESS.md`](SCC_RELEASE_PROCESS.md). Un module « Stable » est **gelé**
sauf correction de bug critique ou chantier de migration dédié. La dépréciation et
l'archivage suivent la §9.

## 6. Politique de versionnement

Trois axes de version, distincts et non interchangeables :

| Version | Portée | Format | Source |
|---------|--------|--------|--------|
| **Paquet** | code d'un composant | SemVer `MAJEUR.MINEUR.CORRECTIF` | `__version__` |
| **Schéma / contrat** | format d'échange | `MAJEUR.MINEUR` | `SCHEMA_VERSION` (Fondation) |
| **Objet** | contenu d'un `SccObject` | entier croissant | `version` |

Règles :

- **CORRECTIF** : correction sans changement d'API ni de contrat.
- **MINEUR** : ajout rétrocompatible (nouveau champ optionnel, nouvelle capacité).
- **MAJEUR** : rupture d'API ou de contrat — **toujours** accompagnée d'une nouvelle
  version de schéma et d'un ADR (§11 de la Constitution, [`SCC_DECISION_RECORD.md`](SCC_DECISION_RECORD.md)).
- Chaque release est **taguée** et consignée dans un journal de changements
  (`00_SYSTEM/11_CHANGELOG/` au niveau écosystème ; `CHANGELOG` par dépôt si utile).

## 7. Politique de compatibilité

- Tout document échangé porte sa `schema_version`.
- Compatibilité : **même majeur**, et **mineur fourni ≥ mineur requis**
  (voir `foundation/docs/COMPATIBILITY.md`).
- Un consommateur **vérifie la compatibilité à la frontière**, avant de traiter.
- Les `from_dict` sont **tolérants** (champs absents comblés, inconnus ignorés) :
  c'est la règle qui absorbe les évolutions mineures sans casse.

## 8. Politique de migration

- Aucune migration « big bang ». On migre **par petits pas rétrocompatibles**,
  chacun testé et versionné (voir `foundation/docs/MIGRATION.md`).
- Un moteur gelé n'est migré que dans un **chantier dédié**, validé séparément.
- Le pont `SccObject.from_legacy` est le point d'entrée canonique.
- Toute migration impactant les empreintes ou les clés (ex. SHA-1 → SHA-256)
  planifie explicitement une **réindexation** (voir `FUTURE_REFACTORING.md`).

## 9. Politique de dépréciation

1. **Annonce** : marquer l'élément déprécié dans la doc + un ADR, avec la version
   de retrait prévue et l'alternative recommandée.
2. **Période de grâce** : au moins une version mineure de coexistence ; l'ancien et
   le nouveau fonctionnent en parallèle.
3. **Retrait** : uniquement lors d'une version **majeure**, jamais avant.
4. **Archivage** : le composant/document retiré est déplacé sous `99_ARCHIVES/`
   (jamais supprimé) avec la date et la raison.

## 10. Politique documentaire

- Tout composant possède : `README.md`, un dossier `docs/`, et un rapport de
  livraison.
- La documentation est **complète** (architecture, contrats, extensions) et
  **à jour** : une PR qui change un contrat met à jour la doc dans la même livraison.
- Les documents de gouvernance vivent dans `00_SYSTEM/` (racine de gouvernance).
- Langue de référence : **français**. Le code et les identifiants restent en
  conventions techniques (anglais court) définies par la Fondation.

## 11. Politique Git

- **Un composant = un dépôt** Git séparé ; branche par défaut `main`.
- **Commits conventionnels** : `type(scope): sujet` (`feat`, `fix`, `docs`,
  `test`, `refactor`, `chore`). Sujet à l'impératif, concis.
- Chaque commit d'auteur assisté porte le *trailer* `Co-Authored-By` requis.
- On ne committe **jamais** : sorties runtime, caches, secrets, données réelles.
  Les dossiers runtime sont conservés par `.gitkeep` et ignorés par `.gitignore`.
- Une livraison = un état **testé, vert, propre** (aucune pollution runtime).

## 12. Politique GitHub

- Organisation/compte : **`serorcreative`**. Tous les dépôts sont **privés** par
  défaut ; le passage en public est une **décision explicite** (ADR).
- Nommage : dépôt `SCC_<NOM>`, paquet `scc_<nom>`, CLI `scc-<nom>`.
- Description de dépôt claire, en une phrase.
- La visibilité, les collaborateurs et les protections de branche relèvent de
  l'architecte principal.

## 13. Politique qualité

- **Zéro dépendance externe** dans le socle (bibliothèque standard uniquement) ;
  toute dépendance lourde est optionnelle et isolée derrière une interface.
- Architecture **modulaire** : une responsabilité par module, testable isolément.
- **Factorisation d'abord** : toute duplication constatée est signalée dans
  `FUTURE_REFACTORING.md` ou corrigée si elle est dans le périmètre du chantier.
- Python **moderne** et compatible `>=3.9` ; `from __future__ import annotations`.
- Revue obligatoire via [`SCC_REVIEW_CHECKLIST.md`](SCC_REVIEW_CHECKLIST.md).

## 14. Politique sécurité

- **Aucun secret** dans un dépôt (clés, jetons, identifiants). Les secrets vivent
  hors Git (`00_SYSTEM/03_SECRETS/`, non versionné).
- **Aucune donnée réelle** ni export utilisateur (OpenAI, etc.) dans un dépôt ou un
  test : uniquement des **fixtures** générées.
- Décompression et lecture de fichiers : se prémunir des entrées malveillantes
  (ex. « zip slip ») — déjà appliqué dans INGESTION.
- Le moindre privilège s'applique aux accès (GitHub, services, clés).

## 15. Politique tests

- **pytest** ; tests unitaires **et** d'intégration ; exécution locale via le venv
  de référence.
- **Tous les tests verts** est une condition de livraison **non négociable**.
- **Aucune régression** : un composant gelé garde ses tests verts.
- Déterminisme : horloge et fabrique d'identifiants **injectables** ; pas de
  dépendance à l'heure réelle ni à l'aléa dans les tests.
- Isolation : les tests écrivent en répertoires temporaires ; **aucune pollution**
  des dossiers du dépôt.

## 16. Politique validation

- Une livraison est validée si : architecture conforme, contrats respectés, doc à
  jour, tests verts, aucune régression, checklist de revue satisfaite, aucune
  pollution, aucun moteur gelé modifié hors bug critique.
- Toute **décision structurante** (rupture de contrat, nouvelle version majeure,
  passage public, nouveau composant) exige un **ADR** ([`SCC_DECISION_RECORD.md`](SCC_DECISION_RECORD.md)).
- L'architecte principal prononce la validation finale d'un chantier.

---

## Référentiel de gouvernance

| Document | Rôle |
|----------|------|
| [`FOUNDATION_PRINCIPLES.md`](FOUNDATION_PRINCIPLES.md) | Constitution (principes immuables) |
| `SCC_GOVERNANCE.md` (ce document) | loi organique (politiques) |
| [`SCC_RELEASE_PROCESS.md`](SCC_RELEASE_PROCESS.md) | maturité des releases |
| [`SCC_MODULE_TEMPLATE.md`](SCC_MODULE_TEMPLATE.md) | modèle de tout futur module |
| [`SCC_REVIEW_CHECKLIST.md`](SCC_REVIEW_CHECKLIST.md) | revue de livraison |
| [`SCC_DECISION_RECORD.md`](SCC_DECISION_RECORD.md) | modèle des ADR |
| [`SCC_ARCHITECTURE_MAP.md`](SCC_ARCHITECTURE_MAP.md) | carte de l'écosystème |
| [`FUTURE_REFACTORING.md`](FUTURE_REFACTORING.md) | registre d'améliorations |

## Révision de la gouvernance

Ce document évolue par **ajout** et par **ADR**. Toute modification est datée et
versionnée (bandeau d'en-tête). La gouvernance ne se contourne pas au cas par cas :
elle se **révise explicitement**.
