# ADR-0002 — Fondation commune SCC

- **Statut** : Accepté
- **Date** : 2026-07-06
- **Décideur(s)** : Architecte principal SCC
- **Chantier** : SCC-ADR-001
- **Composants impactés** : `00_SYSTEM/foundation` ; les 5 moteurs (adoption progressive) ; runtime
- **Doctrines liées** : Constitution (Articles 1, 2, 5) ; [[SCC-DOC-0001]], [[SCC-DOC-0012]], [[SCC-DOC-0020]], [[SCC-DOC-0021]], [[SCC-DOC-0024]]

## Contexte

Plusieurs composants SCC ont besoin des mêmes primitives : objets cognitifs,
Job/Event, horodatage UTC, identifiants, empreintes, rapports de vérification.
Sans socle partagé, chacun les réimplémente — d'où un risque d'hétérogénéité
(l'audit relève par exemple SHA-1 vs SHA-256 selon les moteurs).

## Problème

Comment factoriser les primitives communes **sans** créer de dépendance qui
recouplerait les moteurs entre eux ou à un cœur mouvant, et sans imposer une
migration risquée aux composants déjà gelés ?

## Décision

SCC se dote d'une **Fondation commune** (`scc_foundation`) régie par deux
invariants constitutionnels :

1. **La Fondation ne dépend d'aucun moteur** (Article 1). L'audit confirme :
   **aucune dépendance Fondation → moteur**.
2. **Les moteurs peuvent dépendre de la Fondation** (Article 2), mais **ne le
   doivent pas** : l'adoption est **progressive et optionnelle** ([[SCC-DOC-0011]]
   migration progressive), afin de ne jamais casser un moteur gelé.

Propriétés de la Fondation :

- **Sans dépendance externe** ([[SCC-DOC-0020]]) : stdlib pur.
- **Déterministe et injectable** ([[SCC-DOC-0021]]) : horloge et fabrique
  d'identifiants injectables (variantes système et déterministe pour les tests).
- **Protocols plutôt qu'héritage** ([[SCC-DOC-0024]], Article 5) : les contrats
  sont exprimés en `Protocol`, pas en hiérarchies de classes.
- **Ressource commune avant duplication** ([[SCC-DOC-0012]]) : dès qu'une primitive
  est partagée, elle a vocation à vivre dans la Fondation plutôt qu'être copiée.

## Justification

- Centraliser les primitives **réduit l'hétérogénéité** et le coût de maintenance,
  tout en gardant les moteurs découplés **entre eux** (ils ne dépendent que du
  socle, jamais l'un de l'autre).
- L'**isolation de la Fondation** (Article 1) empêche le socle de devenir un point
  de recouplage : rien de métier n'y remonte.
- L'**adoption optionnelle** respecte le gel des composants stables
  ([[SCC-DOC-0028]]) : on n'impose pas une réécriture à un moteur figé et testé.

## Conséquences

- **Positives** : primitives cohérentes, testables, réutilisables ; découplage
  préservé ; base saine pour le Runtime (qui réimplémente aujourd'hui certaines
  primitives en stdlib pur, prêtes à converger vers la Fondation).
- **Négatives / coûts** : tant que l'adoption n'est pas faite, la Fondation reste à
  capacités **latentes** — duplication temporaire (horloge, IDs, rapports) entre
  socle, moteurs et runtime. Migration à planifier (R-05, RF-001…004).
- **Compatibilité / migration** : migration **progressive**, encadrée par ADR le
  moment venu ; aucune rupture imposée aujourd'hui.

## Alternatives étudiées

1. **Pas de fondation, duplication assumée** — rejeté : hétérogénéité croissante,
   corrections à répéter n fois.
2. **Fondation dont dépendent obligatoirement tous les moteurs** — rejeté :
   violerait le gel des moteurs stables et imposerait une migration en bloc risquée.
3. **Fondation avec dépendances externes** (frameworks utilitaires) — rejeté :
   contredit la sobriété ([[SCC-DOC-0020]]) et fragilise la reproductibilité.
4. **Héritage de classes de base communes** — rejeté au profit des `Protocol`
   (Article 5, [[SCC-DOC-0024]]) : couplage structurel plus faible.

## Impacts

- **Architecture** : introduit un socle transverse **non intrusif**.
- **Moteurs** : inchangés tant que l'adoption n'est pas décidée (respecte le gel).
- **Runtime** : conçu pour converger vers la Fondation sans dépendre d'elle
  aujourd'hui ([[ADR-0003]]).
- **Risque** : cadre la maîtrise de RISK-01/02 (empreintes hétérogènes), à résorber
  par migration progressive.

## Références

- Constitution : Articles 1 (Fondation indépendante), 2 (moteurs peuvent en
  dépendre), 5 (Protocols).
- Doctrines : [[SCC-DOC-0001]] Foundation-first · [[SCC-DOC-0012]] Ressource commune
  avant duplication · [[SCC-DOC-0020]] Sans dépendance externe · [[SCC-DOC-0021]]
  Déterminisme et injectabilité · [[SCC-DOC-0024]] Protocols plutôt qu'héritage ·
  [[SCC-DOC-0011]] Migration progressive · [[SCC-DOC-0028]] Gel des composants stables.
- Revue : [`readiness/SCC_GAP_ANALYSIS.md`](../readiness/SCC_GAP_ANALYSIS.md) (GAP-03),
  [`readiness/SCC_RISKS.md`](../readiness/SCC_RISKS.md) (RISK-01/02).
- ADR liés : [[ADR-0000]], [[ADR-0001]], [[ADR-0003]].
