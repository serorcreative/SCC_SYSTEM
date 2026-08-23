# ADR-0000 — Architecture générale de Seror Créative Core

- **Statut** : Accepté
- **Date** : 2026-07-06
- **Décideur(s)** : Architecte principal SCC
- **Chantier** : SCC-ADR-001
- **Composants impactés** : transverse (tout l'écosystème SCC)
- **Doctrines liées** : Constitution (Articles 1–9) ; [[SCC-DOC-0001]], [[SCC-DOC-0004]], [[SCC-DOC-0009]], [[SCC-DOC-0018]], [[SCC-DOC-0019]] ; Gouvernance §16

> ADR fondateur. Il fixe la forme d'ensemble de SCC et **adopte formellement le
> registre ADR** comme mémoire officielle des décisions (méta-décision incluse,
> conformément à [[SCC-DOC-0009]] et au modèle [`SCC_DECISION_RECORD.md`](../SCC_DECISION_RECORD.md)).

## Contexte

Seror Créative Core (SCC) est un « cerveau numérique » modulaire. Il a été
construit par couches successives : une Constitution (principes immuables), une
gouvernance, un corpus de doctrines, des catalogues (capabilities, skills,
workflows, agents), un méta-modèle, cinq moteurs cognitifs, un orchestrateur, une
fondation commune et un Runtime. Au terme de la revue de préparation
(`SCC-CORE-READINESS-001`), l'ensemble est déclaré **READY WITH WARNINGS**.

Ces choix structurants existaient dans les faits mais n'avaient jamais été
**figés dans un registre de décisions**. Le présent ADR ouvre ce registre et
consigne la décision de plus haut niveau : *quelle est l'architecture générale de
SCC ?*

## Problème

Comment organiser un système cognitif destiné à durer des années, à évoluer sans
se contredire, et à accueillir demain une intelligence lourde (BrainAI) — sans
que la complexité ne rende l'ensemble illisible, couplé ou irréversible ?

## Décision

SCC adopte une **architecture en couches, modulaire et découplée**, dont les
invariants sont :

1. **Séparation stricte des responsabilités** — un composant = une raison d'être
   (moteurs cognitifs, orchestrateur, fondation, runtime, gouvernance), un dépôt
   par composant ([[SCC-DOC-0008]], [[SCC-DOC-0018]]).
2. **Couplage par contrats de données uniquement** — aucun import croisé entre
   moteurs ; la communication passe par des fichiers JSON/JSONL versionnés
   (détaillé dans [[ADR-0001]]).
3. **Fondation commune non intrusive** — socle partagé dont **rien ne dépend
   obligatoirement**, et qui **ne dépend d'aucun moteur** ([[ADR-0002]], Article 1).
4. **Flux cognitif linéaire et acyclique** — ingestion → extraction → mémoire →
   connaissance → raisonnement, chaîné par l'orchestrateur ([[ADR-0004]]).
5. **Exécution gouvernée** — un Runtime officiel orchestre sans décider, sous le
   contrôle de la gouvernance des Agents et de la règle T3 ([[ADR-0003]], [[ADR-0005]]).
6. **Modèle du monde explicite** — un méta-modèle formalise entités et relations
   ([[ADR-0006]]).
7. **Architecture avant implémentation, décisions tracées** — toute décision
   structurante produit un ADR immuable ([[SCC-DOC-0004]], [[SCC-DOC-0009]],
   [[SCC-DOC-0019]]).
8. **Préparation, non intégration, de l'intelligence lourde** — BrainAI est un
   point d'extension branchable, jamais un prérequis du socle ([[ADR-0007]]).

Cet ADR **adopte** également le processus ADR lui-même : les décisions
d'architecture de SCC vivent désormais dans `00_SYSTEM/decisions/`, numérotées
`ADR-NNNN`, selon [`SCC_DECISION_RECORD.md`](../SCC_DECISION_RECORD.md).

## Justification

- La **modularité par contrats** est la seule à garantir qu'un composant puisse
  évoluer, être testé et gelé indépendamment, sans effet de bord sur les autres.
- La **linéarité du flux** rend le raisonnement sur le système tractable : pas de
  cycle, donc pas d'ambiguïté d'ordre ni de dette cachée (confirmé par l'audit :
  aucune dépendance circulaire).
- La **gouvernance intégrée** (T3, vetos) évite qu'un système de plus en plus
  autonome ne prenne des décisions irréversibles sans contrôle humain.
- **Consigner** l'architecture générale dès l'ADR-0000 fournit un point d'ancrage
  stable auquel tous les ADR suivants se rattachent.

## Conséquences

- **Positives** : lisibilité pluriannuelle, testabilité par composant, évolutivité
  additive, onboarding facilité, réversibilité des choix locaux.
- **Négatives / coûts** : redondance apparente (chaque module réimplémente parfois
  des primitives tant que la Fondation n'est pas adoptée — cf. [[ADR-0002]]) ;
  discipline documentaire permanente (un ADR par décision structurante).
- **Compatibilité / migration** : aucune migration ; l'ADR **formalise l'existant**.
- **Suivi** : les décisions dérivées sont détaillées dans [[ADR-0001]]…[[ADR-0007]].

## Alternatives étudiées

1. **Monolithe cognitif** (un seul moteur intégré) — rejeté : couplage total,
   impossible à geler/tester par morceaux, évolution risquée.
2. **Micro-services communicant par réseau** — rejeté à ce stade : complexité
   opérationnelle (réseau, sérialisation, disponibilité) sans bénéfice tant que le
   système est local ; contredit la sobriété visée ([[SCC-DOC-0020]]).
3. **Couplage par imports directs entre moteurs** — rejeté : réintroduit les cycles
   et la fragilité que le découplage par contrats élimine ([[ADR-0001]]).
4. **Pas de registre ADR (notes libres)** — rejeté : perte de la mémoire du
   « pourquoi » ([[SCC-DOC-0009]]).

## Impacts

- **Architecture** : établit le cadre auquel se conforment tous les composants
  présents et futurs.
- **Gouvernance** : active officiellement le registre ADR (support de décision
  identifié comme prérequis R-02 par la revue de préparation).
- **Documentation** : `decisions/README.md` devient l'index de référence.
- **Risque** : lève partiellement RISK-07 (support ADR absent).

## Références

- Constitution : [`FOUNDATION_PRINCIPLES.md`](../FOUNDATION_PRINCIPLES.md) (Articles 1–9).
- Gouvernance : [`SCC_GOVERNANCE.md`](../SCC_GOVERNANCE.md) §16 ; modèle [`SCC_DECISION_RECORD.md`](../SCC_DECISION_RECORD.md).
- Doctrines : [[SCC-DOC-0001]] Foundation-first · [[SCC-DOC-0004]] Architecture avant implémentation · [[SCC-DOC-0009]] ADR obligatoire · [[SCC-DOC-0018]] Séparation des responsabilités · [[SCC-DOC-0019]] Décisions immuables.
- Revue : [`readiness/SCC_READINESS_REPORT.md`](../readiness/SCC_READINESS_REPORT.md).
- ADR liés : [[ADR-0001]], [[ADR-0002]], [[ADR-0003]], [[ADR-0004]], [[ADR-0005]], [[ADR-0006]], [[ADR-0007]].
