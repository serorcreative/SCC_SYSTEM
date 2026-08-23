# ADR-0007 — Readiness et critères d'entrée BrainAI

- **Statut** : Accepté
- **Date** : 2026-07-06
- **Décideur(s)** : Architecte principal SCC
- **Chantier** : SCC-ADR-001 (formalise `SCC-CORE-READINESS-001`)
- **Composants impactés** : transverse ; futur `BrainAI` ; runtime (point d'extension)
- **Doctrines liées** : [[SCC-DOC-0009]], [[SCC-DOC-0013]], [[SCC-DOC-0014]], [[SCC-DOC-0028]], [[SCC-DOC-0029]]

## Contexte

Avant de construire une intelligence lourde (BrainAI) au-dessus de SCC, une revue
de préparation (`SCC-CORE-READINESS-001`) a audité l'écosystème : catalogues,
références croisées, dépendances, tests des moteurs. Verdict : **READY WITH
WARNINGS** — prêt, sous réserve de prérequis de **matérialisation** et de **support
de décision**.

## Problème

À quelles conditions **objectives** peut-on déclarer SCC prêt à recevoir BrainAI,
et quelles sont les **portes d'entrée** (prérequis bloquants vs recommandations)
qui conditionnent le démarrage — sans se payer de mots ni cacher de dette ?

## Décision

SCC officialise le **verdict de préparation** et fige ses **critères d'entrée
BrainAI** :

1. **Verdict** : *READY WITH WARNINGS* — spécification complète, cohérente,
   intègre et testée (**396/396 tests moteurs verts**, **0 référence brisée**,
   **aucun import croisé**, **aucune dépendance circulaire**), **aucun risque
   critique**.
2. **Prérequis bloquants (P1)** avant construction du Runtime BrainAI :
   - **R-01** — matérialiser le méta-modèle en **graphe interrogeable**, encadré par
     un ADR ([[ADR-0006]]).
   - **R-02** — créer le registre `decisions/` (**le présent chantier SCC-ADR-001**)
     et l'ADR du Runtime inscrivant les garde-fous ([[ADR-0003]], [[ADR-0005]]).
3. **Garde-fou d'entrée non négociable** : BrainAI se branche par un **point
   d'extension** (port superviseur, [[SCC-DOC-0029]]) et reste **subordonné à la
   gouvernance** — il *conseille et enrichit*, il **ne gouverne pas** ; la règle
   dure T3 et les vetos demeurent souverains ([[ADR-0005]]).
4. **Conditions de maturité** (doctrines de livraison) : documentation à jour
   ([[SCC-DOC-0013]]), tests verts ([[SCC-DOC-0014]]), composants stables gelés
   ([[SCC-DOC-0028]]), décisions tracées ([[SCC-DOC-0009]]).
5. **Recommandations parallélisables (P2–P4)** : R-03 (schema_version généralisé),
   R-04 (navigabilité), R-05 (migration Fondation), R-06 (décider de `08_API`),
   R-07 (première règle LLM), R-08 (boucle Job/Event), R-09 (intégrité documentaire).

## Justification

- Fonder le verdict sur des **vérifications automatiques** (et non une appréciation)
  rend la préparation **objective et rejouable**.
- Distinguer **prérequis bloquants** et **recommandations** évite deux écueils
  symétriques : démarrer sur une dette cachée, ou repousser indéfiniment le
  démarrage pour des améliorations non bloquantes.
- Inscrire le **garde-fou d'entrée** dès l'ADR de readiness garantit que
  l'intelligence lourde arrivera **sous** la gouvernance, jamais au-dessus.

## Conséquences

- **Positives** : feu vert conditionnel clair ; critères d'entrée opposables ;
  trajectoire connue (R-01…R-09) ; sûreté préservée à l'arrivée de BrainAI.
- **Négatives / coûts** : R-01 (graphe) reste à réaliser pour lever le dernier
  prérequis bloquant ; les warnings (Fondation non adoptée, navigabilité, densité
  inférentielle) restent à résorber selon la trajectoire.
- **Compatibilité / migration** : aucune ; l'ADR **acte un état** et des critères.

## Alternatives étudiées

1. **Déclarer *READY* sans réserve** — rejeté : masquerait W-1 (graphe non
   matérialisé) et W-2 (Fondation non adoptée), donc une dette cachée.
2. **Déclarer *NOT READY* jusqu'à zéro warning** — rejeté : bloquerait le projet
   pour des améliorations non bloquantes, contre l'esprit de la migration
   progressive ([[SCC-DOC-0011]]).
3. **Intégrer BrainAI sans garde-fou d'entrée** — rejeté : mettrait l'intelligence
   au-dessus de la gouvernance, en contradiction frontale avec [[ADR-0005]].
4. **Critères qualitatifs (appréciation d'expert)** — rejeté au profit de
   vérifications automatiques mesurables.

## Impacts

- **Architecture** : fixe la porte d'entrée de la couche la plus haute (BrainAI).
- **Runtime** : son port `SupervisorPort` est le point de branchement conforme à ce
  critère ([[ADR-0003]]).
- **Suivi** : R-01 (graphe) est le prochain prérequis bloquant à traiter ; les
  P2–P4 sont planifiables en parallèle.
- **Risque** : ce chantier lève R-02 ; les risques résiduels sont suivis dans
  [`SCC_RISKS.md`](../readiness/SCC_RISKS.md).

## Références

- Revue : [`readiness/SCC_READINESS_REPORT.md`](../readiness/SCC_READINESS_REPORT.md)
  (verdict, R-01…R-09), [`SCC_GAP_ANALYSIS.md`](../readiness/SCC_GAP_ANALYSIS.md),
  [`SCC_RISKS.md`](../readiness/SCC_RISKS.md), [`SCC_TRACEABILITY_MATRIX.md`](../readiness/SCC_TRACEABILITY_MATRIX.md).
- Doctrines : [[SCC-DOC-0009]] ADR obligatoire · [[SCC-DOC-0013]] Documentation
  avant livraison · [[SCC-DOC-0014]] Tests avant livraison · [[SCC-DOC-0028]] Gel des
  composants stables · [[SCC-DOC-0029]] Intelligence lourde optionnelle et branchable.
- ADR liés : [[ADR-0000]], [[ADR-0003]], [[ADR-0005]], [[ADR-0006]].
