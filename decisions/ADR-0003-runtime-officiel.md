# ADR-0003 — Runtime officiel SCC

- **Statut** : Accepté
- **Date** : 2026-07-06
- **Décideur(s)** : Architecte principal SCC
- **Chantier** : SCC-ADR-001 (formalise la construction `SCC-RUNTIME-001`)
- **Composants impactés** : `07_RUNTIME` ; orchestrateur (réutilisé) ; moteurs (orchestrés, non modifiés)
- **Doctrines liées** : [[SCC-DOC-0015]], [[SCC-DOC-0021]], [[SCC-DOC-0026]], [[SCC-DOC-0027]], [[SCC-DOC-0029]]

## Contexte

La revue de préparation identifie le Runtime comme prérequis R-02 : l'orchestrateur
était un « proto-runtime », mais il manquait une **couche d'exécution officielle**
capable d'ouvrir des sessions, d'ordonnancer des jobs, d'appliquer la gouvernance
et de tracer, tout en préparant le futur branchement de BrainAI. Le chantier
`SCC-RUNTIME-001` a construit ce Runtime (`07_RUNTIME`, v1.0.0, 29 tests verts).

## Problème

Comment faire « tourner le cerveau » — exécuter des tâches de bout en bout à
travers les moteurs — **sans** dupliquer le chaînage, **sans** modifier les
moteurs, **sans** introduire de LLM ni de réseau dans le socle, et en **gardant la
gouvernance souveraine** sur l'exécution ?

## Décision

SCC adopte un **Runtime officiel** (`scc_runtime`) dont les invariants sont :

1. **Il orchestre, il ne décide pas** : il instancie des rôles d'agents, applique
   des workflows, respecte les doctrines et **fait appliquer** la gouvernance ; la
   logique cognitive reste dans les moteurs.
2. **Réutilisation de l'orchestrateur** pour atteindre les moteurs (chargé
   dynamiquement), **aucun moteur importé en dur ni modifié** ([[ADR-0004]],
   [[ADR-0001]]).
3. **Noyau stdlib pur** : aucune donnée RAW, **aucun appel LLM**, **aucune API
   réseau** ; hermétiquement testable.
4. **Gouvernance exécutable intégrée** : autonomie A0–A4, confiance T1–T3, **règle
   dure T3** et vetos spécialisés appliqués avant tout ordonnancement ([[ADR-0005]],
   [[SCC-DOC-0015]] gouvernance avant extension).
5. **Déterminisme** : horloge et fabrique d'identifiants injectables
   ([[SCC-DOC-0021]]).
6. **Extensibilité sans modifier le cœur** ([[SCC-DOC-0026]]) : nouveaux handlers,
   vetos et le superviseur BrainAI s'ajoutent par enregistrement/injection.
7. **Sorties hors versionnement** ([[SCC-DOC-0027]]) : sessions, journaux et
   rapports d'exécution ne sont jamais commités.
8. **Intelligence lourde branchable** ([[SCC-DOC-0029]]) : un port `SupervisorPort`
   (inerte par défaut) prépare BrainAI sans l'intégrer ([[ADR-0007]]).

## Justification

- **Ne pas dupliquer** le chaînage évite deux vérités concurrentes sur l'ordre du
  flux ; le Runtime **délègue** à l'orchestrateur éprouvé.
- Un **noyau sans LLM ni réseau** garantit des tests hermétiques, reproductibles, et
  une frontière nette avec l'intelligence lourde future.
- **Placer la gouvernance dans le chemin d'exécution** (et non à côté) rend le
  garde-fou T3 **non contournable** par un Runtime autonome — la revue signalait
  précisément ce risque préventif.

## Conséquences

- **Positives** : le cerveau est exécutable de bout en bout ; garde-fous actifs à
  l'exécution ; audit intégral (journal d'événements append-only) ; base prête pour
  BrainAI.
- **Négatives / coûts** : le Runtime réimplémente en stdlib certaines primitives de
  la Fondation (duplication temporaire, cf. [[ADR-0002]]) ; ordonnanceur volontairement
  mono-thread et déterministe (pas de concurrence dans le socle).
- **Compatibilité / migration** : aucune ; le Runtime consomme les contrats
  existants sans y toucher.

## Alternatives étudiées

1. **Étendre l'orchestrateur en Runtime** — rejeté : mélangerait chaînage et
   exécution/gouvernance, brouillant la séparation des responsabilités
   ([[SCC-DOC-0018]]).
2. **Runtime important les moteurs directement** — rejeté : violerait le découplage
   ([[ADR-0001]]) et le gel des moteurs.
3. **Intégrer un LLM dès le socle** — rejeté : contredirait [[SCC-DOC-0029]] et
   romprait l'hermétisme des tests ; BrainAI doit rester optionnel et branchable.
4. **Gouvernance appliquée en post-contrôle** — rejeté : un contrôle *a posteriori*
   n'empêche pas l'action T3 ; la règle doit être *dans* le chemin de soumission.

## Impacts

- **Architecture** : ajoute la couche d'exécution (07) entre l'orchestrateur et le
  futur BrainAI.
- **Gouvernance** : matérialise la règle T3 et les vetos en décisions déterministes
  ([[ADR-0005]]).
- **Risque** : lève le risque « contournement du garde-fou T3 par un Runtime
  autonome » en l'inscrivant dans le code du chemin d'exécution.

## Références

- Doctrines : [[SCC-DOC-0015]] Gouvernance avant extension · [[SCC-DOC-0021]]
  Déterminisme et injectabilité · [[SCC-DOC-0026]] Extensibilité sans modifier le
  cœur · [[SCC-DOC-0027]] Runtime hors versionnement · [[SCC-DOC-0029]] Intelligence
  lourde optionnelle et branchable.
- Composant : `07_RUNTIME/` (docs `ARCHITECTURE`, `POLICIES`, `BRAINAI_INTEGRATION`).
- Revue : [`readiness/SCC_READINESS_REPORT.md`](../readiness/SCC_READINESS_REPORT.md) (R-02, R-08).
- ADR liés : [[ADR-0000]], [[ADR-0001]], [[ADR-0004]], [[ADR-0005]], [[ADR-0007]].
