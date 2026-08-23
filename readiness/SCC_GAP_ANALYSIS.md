# SCC — Analyse des écarts (Gap Analysis)

> Audit `SCC-CORE-READINESS-001`. Emplacement : `01_CCSC/00_SYSTEM/readiness/`.
> Version : 1.0 — 2026-07-06.

Ce document recense les **écarts** entre l'état actuel de SCC et ce qui est requis
pour construire le **Runtime BrainAI**. Chaque écart est classé par sévérité
(critique / majeur / mineur) et renvoie à une recommandation
([`SCC_RISKS.md`](SCC_RISKS.md)).

Rappel : le cerveau est **entièrement spécifié** (spec) et **entièrement testé**
(moteurs). Les écarts portent surtout sur la **matérialisation** et l'**adoption**,
pas sur la conception.

---

## GAP-01 — Méta-modèle non matérialisé *(majeur)*

- **Constat** : le méta-modèle (15 entités, 16 relations, grammaire) est
  **conceptuel** (documentaire). Il n'existe pas encore de **graphe interrogeable**
  dérivé des catalogues.
- **Impact BrainAI** : BrainAI a besoin d'un **modèle du monde navigable** (nœuds +
  arêtes) pour interroger, planifier et tracer. Sans matérialisation, ces opérations
  restent manuelles.
- **Prérequis** : oui, pour la navigation automatique du graphe.
- **Recommandation** : R-01 (prérequis) — matérialiser le graphe (dérivé des
  identifiants stables des catalogues) via un chantier dédié + ADR.

## GAP-02 — Références « par plage » non navigables *(mineur)*

- **Constat** : plusieurs fiches d'Agents listent leurs Skills/Capabilities par
  **plage** (`[[SCC-SKILL-0010]]…[[SCC-SKILL-0015]]`), laissant les éléments
  intermédiaires **sans lien explicite**. 4 capabilities et 6 skills sont concernés
  (voir [`SCC_TRACEABILITY_MATRIX.md`](SCC_TRACEABILITY_MATRIX.md) §3.1).
- **Impact BrainAI** : couverture fonctionnelle **présente**, mais **navigabilité
  machine incomplète** — une arête explicite manque pour les nœuds intermédiaires.
- **Prérequis** : non bloquant, mais à corriger **avant** la matérialisation du
  graphe (GAP-01), sinon le graphe hérite de trous.
- **Recommandation** : R-04 — expanser les notations par plage en liens explicites.

## GAP-03 — Fondation non adoptée par les moteurs *(majeur)*

- **Constat** : `SCC_FOUNDATION` est complète et testée (98 tests), mais **aucun
  moteur ne l'a adoptée** (capacités `Latente` ; RF-001…RF-009 dans
  `FUTURE_REFACTORING.md`). Les moteurs conservent leurs primitives locales
  (Report, horloge, empreintes SHA-1, provenance divergente…).
- **Impact BrainAI** : BrainAI peut fonctionner sur les **contrats actuels**
  (fichiers d'échange existants), donc **non bloquant**. Mais l'hétérogénéité
  (SHA-1 vs SHA-256, modèles de provenance/relations divergents) complique une
  exploitation uniforme.
- **Prérequis** : non pour un premier Runtime ; recommandé pour l'uniformité durable.
- **Recommandation** : R-05 — planifier la migration (RF-001…004 prioritaires),
  après le premier Runtime.

## GAP-04 — API (`08_API`) non construite *(mineur)*

- **Constat** : le module `08_API` n'existe pas (dossier vide). L'exposition réseau
  des capacités/contrats n'est pas encore réalisée.
- **Impact BrainAI** : un premier Runtime peut consommer **directement les contrats
  de fichiers** (comme l'Orchestrateur), donc **non bloquant**. L'API devient utile
  pour une exposition externe/multi-clients.
- **Prérequis** : non pour un Runtime local ; oui pour un accès en service.
- **Recommandation** : R-06 — décider (ADR) de construire `08_API` ou de différer.

## GAP-05 — Dossier `decisions/` (ADR) non matérialisé *(mineur)*

- **Constat** : le processus ADR est **défini** (`SCC_DECISION_RECORD.md`) et
  référencé (`ADR-0000` méta), mais le dossier `00_SYSTEM/decisions/` et le
  méta-ADR **n'existent pas encore**.
- **Impact BrainAI** : les décisions structurantes à venir (matérialisation, API,
  Runtime) **doivent** être tracées ; l'absence du support d'ADR est une lacune de
  gouvernance à combler **au moment** de ces décisions.
- **Prérequis** : oui, dès la première décision structurante du Runtime.
- **Recommandation** : R-02 — créer `decisions/` + `ADR-0000` + l'ADR du Runtime.

## GAP-06 — Densité des relations de connaissance *(mineur)*

- **Constat** : dans la chaîne « pure » (démo orchestrateur), les étiquettes
  d'extraction se limitent à `type`+`source` ; après filtrage du bruit, le graphe
  sémantique produit **peu d'arêtes dérivées**, et le raisonnement **peu
  d'inférences**. Les relations explicites nécessitent des **liens mémoire** (acte
  humain ou enrichissement).
- **Impact BrainAI** : le raisonnement symbolique produit surtout des **réponses
  ancrées** et de la **priorisation** ; l'inférence dense dépendra d'un enrichissement
  (liens, sémantique, LLM).
- **Prérequis** : non ; c'est une **limite de profondeur fonctionnelle**, déjà
  documentée.
- **Recommandation** : R-07 — enrichir les relations et brancher une première règle
  LLM (interface `Rule`) après le Runtime.

## GAP-07 — Défaut mineur de référence *(corrigé)*

- **Constat** : une référence brisée (`SCC-CAP-0000`, placeholder) dans
  `SCC-SKILL-0042`.
- **Statut** : **corrigée pendant l'audit** ; intégrité rétablie (0 référence
  brisée).

---

## Synthèse des écarts

| # | Écart | Sévérité | Bloquant pour BrainAI ? |
|---|-------|----------|--------------------------|
| GAP-01 | Méta-modèle non matérialisé | Majeur | Prérequis pour la navigation auto |
| GAP-02 | Références par plage | Mineur | Non (à corriger avant matérialisation) |
| GAP-03 | Fondation non adoptée | Majeur | Non (contrats actuels suffisent) |
| GAP-04 | API non construite | Mineur | Non (accès fichiers possible) |
| GAP-05 | `decisions/` non matérialisé | Mineur | À combler dès la 1re décision |
| GAP-06 | Faible densité de relations | Mineur | Non (limite fonctionnelle) |
| GAP-07 | Référence brisée | Mineur | Corrigé |

**Aucun écart n'est classé *critique* ni *bloquant* pour construire un premier
Runtime BrainAI.** Les deux écarts *majeurs* (GAP-01, GAP-03) portent sur la
matérialisation et l'adoption, non sur la validité de la conception.
