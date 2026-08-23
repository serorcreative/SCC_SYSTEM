# SCC — Registre des risques

> Audit `SCC-CORE-READINESS-001`. Emplacement : `01_CCSC/00_SYSTEM/readiness/`.
> Version : 1.0 — 2026-07-06.

Risques identifiés en vue de la construction du **Runtime BrainAI**, classés
**critique / majeur / mineur**, avec cause, impact, mitigation et recommandation
priorisée. Aucun risque **critique** n'a été identifié.

Échelle de sévérité :
- **Critique** : empêche ou compromet gravement la construction/l'exploitation.
- **Majeur** : n'empêche pas, mais dégrade fortement la qualité/l'uniformité si non
  traité.
- **Mineur** : impact limité, contournable.

---

## Risques d'évolution

### RISK-01 — Migration Fondation à impact d'empreinte *(majeur)*
- **Cause** : les moteurs utilisent SHA-1 ; la Fondation standardise SHA-256
  (RF-004). Une migration change empreintes et clés de déduplication.
- **Impact** : nécessité d'une **réindexation** ; risque d'incohérence si migration
  partielle non coordonnée.
- **Mitigation** : migration par petits pas ([[SCC-WF-0008]]) ; réindexation
  planifiée et versionnée ; ADR obligatoire.
- **Recommandation** : **R-05** (après le premier Runtime).

### RISK-02 — Divergence des contrats sans version de schéma généralisée *(majeur)*
- **Cause** : les contrats actuels (`index.jsonl`, `memory.json`…) ne portent pas
  tous une `schema_version` explicite ; seul `SccObject` (Fondation, *Latent*) la
  définit.
- **Impact** : une évolution d'un contrat pourrait casser silencieusement BrainAI ou
  un consommateur.
- **Mitigation** : estampiller `schema_version` sur les sorties ; vérifier la
  compatibilité à la frontière ([[SCC-DOC-0010]], [[SCC-DOC-0017]]).
- **Recommandation** : **R-03** (avant que BrainAI ne consomme largement).

## Risques techniques

### RISK-03 — Méta-modèle non exécutable *(majeur)*
- **Cause** : le graphe est conceptuel (GAP-01) ; pas d'index interrogeable.
- **Impact** : la navigation/planification/traçabilité automatiques de BrainAI ne
  sont pas encore possibles sans construction préalable.
- **Mitigation** : matérialiser un graphe dérivé des catalogues (clés = identifiants
  stables).
- **Recommandation** : **R-01** (prérequis).

### RISK-04 — Navigabilité incomplète (références par plage) *(mineur)*
- **Cause** : notations `[[X]]…[[Y]]` sans liens intermédiaires (GAP-02).
- **Impact** : trous d'arêtes dans un graphe matérialisé naïvement.
- **Mitigation** : expanser les plages en liens explicites **avant** matérialisation.
- **Recommandation** : **R-04**.

### RISK-05 — Faible densité inférentielle *(mineur)*
- **Cause** : étiquetage d'extraction limité (`type`+`source`) ; relations explicites
  rares sans liens mémoire (GAP-06).
- **Impact** : inférence symbolique peu dense ; valeur du raisonnement surtout dans
  les réponses ancrées et la priorisation.
- **Mitigation** : enrichir les relations (liens mémoire, sémantique) ; règle LLM via
  interface `Rule`.
- **Recommandation** : **R-07** (après le Runtime).

### RISK-06 — Automatisation non éprouvée *(mineur)*
- **Cause** : watchers en détection **ponctuelle** ; contrats `Job`/`Event`
  *Latents* ; orchestration déclenchée manuellement.
- **Impact** : un Runtime autonome devra construire la boucle d'exécution et la
  planification.
- **Mitigation** : s'appuyer sur les contrats `Job`/`Event` de la Fondation ;
  respecter le garde-fou T3.
- **Recommandation** : **R-06 / R-08** (à la conception du Runtime).

## Risques documentaires

### RISK-07 — Décisions non tracées faute de support ADR *(mineur)*
- **Cause** : `decisions/` non matérialisé (GAP-05).
- **Impact** : les décisions structurantes du Runtime pourraient ne pas être tracées.
- **Mitigation** : créer `decisions/` + `ADR-0000` avant la première décision.
- **Recommandation** : **R-02**.

### RISK-08 — Dérive documentaire au fil des ajouts *(mineur)*
- **Cause** : 190+ documents de spécification interconnectés ; risque de références
  brisées lors d'ajouts (un cas déjà rencontré, corrigé).
- **Impact** : intégrité des catalogues dégradée dans le temps.
- **Mitigation** : contrôle d'intégrité des références **avant** chaque livraison
  documentaire ([[SCC-WF-0016]]) ; intégrer au futur graphe.
- **Recommandation** : **R-09** (continu).

## Risques de gouvernance / sécurité

### RISK-09 — Contournement du garde-fou humain par un Runtime autonome *(majeur, préventif)*
- **Cause** : un Runtime BrainAI très autonome pourrait tenter d'automatiser des
  actions **T3** (push, passage public, modification d'un moteur gelé, données
  réelles).
- **Impact** : violation potentielle de la sécurité/gouvernance.
- **Mitigation** : la règle **T3 ⇒ validation humaine** est déjà inscrite dans le
  modèle d'Agents et le méta-modèle ; le Runtime **doit** la respecter par
  conception ; vetos Sécurité/Fondation/Qualité conservés.
- **Recommandation** : **R-01/R-02** (inscrire ces garde-fous dans l'ADR du Runtime).

---

## Synthèse & priorisation des recommandations

| Réf | Recommandation | Priorité | Traite |
|-----|----------------|----------|--------|
| **R-01** | Matérialiser le méta-modèle en graphe interrogeable (+ ADR) | **P1 — prérequis** | RISK-03, GAP-01 |
| **R-02** | Créer `decisions/` + `ADR-0000` + ADR du Runtime (garde-fous T3) | **P1 — prérequis** | RISK-07, RISK-09, GAP-05 |
| **R-03** | Généraliser l'estampillage `schema_version` sur les contrats | **P2** | RISK-02 |
| **R-04** | Expanser les références « par plage » en liens explicites | **P2** | RISK-04, GAP-02 |
| **R-05** | Planifier la migration Fondation (RF-001…004) | **P3 — après Runtime** | RISK-01, GAP-03 |
| **R-06** | Décider (ADR) de construire `08_API` ou de différer | **P3** | RISK-06, GAP-04 |
| **R-07** | Enrichir les relations + 1re règle LLM (interface `Rule`) | **P4 — après Runtime** | RISK-05, GAP-06 |
| **R-08** | Concevoir la boucle d'exécution/planification (Job/Event) | **P3** | RISK-06 |
| **R-09** | Contrôle d'intégrité documentaire continu | **P4 — continu** | RISK-08 |

**Aucun risque critique. Deux prérequis (R-01, R-02) avant de construire le
Runtime ; les autres sont parallélisables ou différables.**
