# SCC — Index des doctrines

> Corpus doctrinal officiel de **Seror Créative Core** — la mémoire normative de SCC.
> Réf. chantier : `SCC-CORE-DOCTRINES-001`. Emplacement : `01_CCSC/00_SYSTEM/doctrines/`.
> Version de l'index : 1.0 — 2026-07-06.

Chaque doctrine est un document autonome et numéroté (`SCC-DOC-NNNN`). Tous les
composants, humains, IA et **BrainAI** s'y réfèrent. Les doctrines complètent la
**Constitution** ([`../FOUNDATION_PRINCIPLES.md`](../FOUNDATION_PRINCIPLES.md)) et
la **gouvernance** ([`../SCC_GOVERNANCE.md`](../SCC_GOVERNANCE.md)).

**Hiérarchie normative** : Constitution ▸ Gouvernance ▸ **Doctrines** ▸ pratiques.
Une doctrine ne peut contredire la Constitution ; elle l'applique ou en précise la
mise en œuvre. Toute évolution doctrinale majeure passe par un ADR
([`../SCC_DECISION_RECORD.md`](../SCC_DECISION_RECORD.md)).

## Statuts possibles

`Adoptée` (en vigueur) · `Proposée` (en discussion) · `Dépréciée` (en retrait) ·
`Remplacée` (par une doctrine plus récente) · `Rejetée` (conservée pour mémoire).

---

## Répertoire complet

| ID | Titre | Statut | Version |
|----|-------|--------|---------|
| [SCC-DOC-0001](SCC-DOC-0001-foundation-first.md) | Foundation First | Adoptée | 1.0 |
| [SCC-DOC-0002](SCC-DOC-0002-contrat-de-donnees.md) | Contrat de données | Adoptée | 1.0 |
| [SCC-DOC-0003](SCC-DOC-0003-aucun-couplage-direct.md) | Aucun couplage direct | Adoptée | 1.0 |
| [SCC-DOC-0004](SCC-DOC-0004-architecture-avant-implementation.md) | Architecture avant implémentation | Adoptée | 1.0 |
| [SCC-DOC-0005](SCC-DOC-0005-factorisation-d-abord.md) | Factorisation d'abord | Adoptée | 1.0 |
| [SCC-DOC-0006](SCC-DOC-0006-append-only.md) | Append Only | Adoptée | 1.0 |
| [SCC-DOC-0007](SCC-DOC-0007-lecture-seule.md) | Lecture seule | Adoptée | 1.0 |
| [SCC-DOC-0008](SCC-DOC-0008-un-composant-un-depot.md) | Un composant = un dépôt | Adoptée | 1.0 |
| [SCC-DOC-0009](SCC-DOC-0009-adr-obligatoire.md) | ADR obligatoire | Adoptée | 1.0 |
| [SCC-DOC-0010](SCC-DOC-0010-compatibilite-ascendante.md) | Compatibilité ascendante | Adoptée | 1.0 |
| [SCC-DOC-0011](SCC-DOC-0011-migration-progressive.md) | Migration progressive | Adoptée | 1.0 |
| [SCC-DOC-0012](SCC-DOC-0012-ressource-commune-avant-duplication.md) | Ressource commune avant duplication | Adoptée | 1.0 |
| [SCC-DOC-0013](SCC-DOC-0013-documentation-avant-livraison.md) | Documentation avant livraison | Adoptée | 1.0 |
| [SCC-DOC-0014](SCC-DOC-0014-tests-avant-livraison.md) | Tests avant livraison | Adoptée | 1.0 |
| [SCC-DOC-0015](SCC-DOC-0015-gouvernance-avant-extension.md) | Gouvernance avant extension | Adoptée | 1.0 |
| [SCC-DOC-0016](SCC-DOC-0016-tracabilite-complete.md) | Traçabilité complète | Adoptée | 1.0 |
| [SCC-DOC-0017](SCC-DOC-0017-versionnement-des-schemas.md) | Versionnement des schémas | Adoptée | 1.0 |
| [SCC-DOC-0018](SCC-DOC-0018-separation-des-responsabilites.md) | Séparation des responsabilités | Adoptée | 1.0 |
| [SCC-DOC-0019](SCC-DOC-0019-decisions-immuables.md) | Décisions immuables | Adoptée | 1.0 |
| [SCC-DOC-0020](SCC-DOC-0020-sans-dependance-externe.md) | Sans dépendance externe | Adoptée | 1.0 |
| [SCC-DOC-0021](SCC-DOC-0021-determinisme-et-injectabilite.md) | Déterminisme et injectabilité | Adoptée | 1.0 |
| [SCC-DOC-0022](SCC-DOC-0022-fixtures-uniquement.md) | Fixtures uniquement | Adoptée | 1.0 |
| [SCC-DOC-0023](SCC-DOC-0023-aucun-secret-en-depot.md) | Aucun secret en dépôt | Adoptée | 1.0 |
| [SCC-DOC-0024](SCC-DOC-0024-protocols-plutot-que-heritage.md) | Protocols plutôt qu'héritage | Adoptée | 1.0 |
| [SCC-DOC-0025](SCC-DOC-0025-tolerance-lecture-rigueur-ecriture.md) | Tolérance en lecture, rigueur en écriture | Adoptée | 1.0 |
| [SCC-DOC-0026](SCC-DOC-0026-extensibilite-sans-modifier-le-coeur.md) | Extensibilité sans modification du cœur | Adoptée | 1.0 |
| [SCC-DOC-0027](SCC-DOC-0027-runtime-hors-versionnement.md) | Runtime hors versionnement | Adoptée | 1.0 |
| [SCC-DOC-0028](SCC-DOC-0028-gel-des-composants-stables.md) | Gel des composants stables | Adoptée | 1.0 |
| [SCC-DOC-0029](SCC-DOC-0029-intelligence-lourde-optionnelle-et-branchable.md) | Intelligence lourde optionnelle et branchable | Adoptée | 1.0 |
| [SCC-DOC-0030](SCC-DOC-0030-rien-ne-se-perd.md) | Rien ne se perd | Adoptée | 1.0 |

**Total : 30 doctrines, toutes `Adoptée` en version 1.0.**

---

## Lecture thématique

### Fondation & architecture
0001 Foundation First · 0002 Contrat de données · 0003 Aucun couplage direct ·
0004 Architecture avant implémentation · 0018 Séparation des responsabilités ·
0024 Protocols plutôt qu'héritage · 0025 Tolérance/rigueur · 0026 Extensibilité
sans modifier le cœur.

### Données, mémoire & traçabilité
0006 Append Only · 0007 Lecture seule · 0016 Traçabilité complète · 0030 Rien ne
se perd.

### Versionnement, compatibilité & migration
0010 Compatibilité ascendante · 0011 Migration progressive · 0017 Versionnement
des schémas · 0028 Gel des composants stables.

### Qualité, sécurité & livraison
0005 Factorisation d'abord · 0012 Ressource commune avant duplication ·
0013 Documentation avant livraison · 0014 Tests avant livraison · 0020 Sans
dépendance externe · 0021 Déterminisme et injectabilité · 0022 Fixtures
uniquement · 0023 Aucun secret en dépôt · 0027 Runtime hors versionnement.

### Gouvernance & décisions
0008 Un composant = un dépôt · 0009 ADR obligatoire · 0015 Gouvernance avant
extension · 0019 Décisions immuables.

### Intelligence & extension
0029 Intelligence lourde optionnelle et branchable.

---

## Structure d'une doctrine

Chaque document doctrinal contient : identifiant, titre, statut, version, date,
objectif, justification, **règle**, exemples, contre-exemples, impacts, composants
concernés, ADR liés, documents liés. Les renvois entre doctrines utilisent la
notation `[[SCC-DOC-NNNN]]`.

## Cycle de vie & gouvernance du corpus

- Une doctrine `Adoptée` fait **autorité** ; sa **règle** est contraignante.
- Le contenu d'une doctrine adoptée évolue par **version** ; une évolution de fond
  qui la remplace crée une nouvelle doctrine liée (statut `Remplacée`), la trace
  étant conservée ([[SCC-DOC-0019]], [[SCC-DOC-0030]]).
- Toute nouvelle doctrine reçoit le **prochain identifiant libre** (`SCC-DOC-0031`,
  …) ; un numéro n'est jamais réattribué.
- L'ajout ou la modification d'une doctrine structurante est tracé par un **ADR**.
