# ADR-0001 — Découplage strict des moteurs par contrats de données

- **Statut** : Accepté
- **Date** : 2026-07-06
- **Décideur(s)** : Architecte principal SCC
- **Chantier** : SCC-ADR-001
- **Composants impactés** : les 5 moteurs (ingestion, extraction, mémoire, connaissance, raisonnement), orchestrateur, runtime
- **Doctrines liées** : Constitution (Articles 3, 4, 9) ; [[SCC-DOC-0002]], [[SCC-DOC-0003]], [[SCC-DOC-0008]], [[SCC-DOC-0010]], [[SCC-DOC-0017]], [[SCC-DOC-0025]]

## Contexte

SCC comporte cinq moteurs cognitifs qui se transmettent le fruit de leur travail
en cascade. Chacun est un paquet Python distinct (`scc_ingestion`,
`scc_extraction`, `scc_memory`, `scc_knowledge`, `scc_reasoning`), développé,
testé et gelé indépendamment. La question du **mode de communication** entre eux
détermine toute la solidité de l'édifice.

## Problème

Comment faire coopérer des composants qui doivent rester **indépendants**, sans
réintroduire de couplage (imports croisés, dépendances de version, cycles) qui
rendrait chaque évolution risquée et chaque test dépendant des autres ?

## Décision

Les moteurs SCC communiquent **exclusivement par contrats de données** :

1. **Aucun import direct** d'un moteur par un autre ([[SCC-DOC-0003]]). L'audit de
   préparation confirme : **zéro import croisé** entre moteurs.
2. Chaque étage **lit** un fichier de contrat produit par l'étage amont et **écrit**
   un fichier de contrat pour l'étage aval, en **JSON/JSONL** ([[SCC-DOC-0002]]) :
   `index.jsonl → candidates.jsonl → memory.json → knowledge.json + graph.json →
   inférences`.
3. Les contrats sont **immuables et additifs** : on n'enlève ni ne renomme un champ
   existant ; on **ajoute** (Articles 3 et 4). Toute rupture exige une nouvelle
   **version de schéma** et un ADR (Article 9, [[SCC-DOC-0017]]).
4. **Tolérance en lecture, rigueur en écriture** ([[SCC-DOC-0025]]) : un lecteur
   ignore les champs qu'il ne connaît pas et applique des valeurs par défaut ; un
   écrivain produit une forme canonique complète.
5. **Un composant = un dépôt** ([[SCC-DOC-0008]]), versionné et gelable seul.

## Justification

- Le couplage par fichiers rend chaque moteur **testable en isolation** (fixtures
  en entrée, contrat vérifié en sortie) — d'où les 396 tests verts sans
  interdépendance.
- L'**acyclicité** du flux est garantie par construction : un fichier ne crée pas
  de cycle. L'audit confirme l'absence de dépendance circulaire.
- L'**additivité** protège la compatibilité ascendante ([[SCC-DOC-0010]]) : un
  ancien lecteur continue de fonctionner face à un contrat enrichi.
- La **substituabilité** : n'importe quel moteur peut être réécrit, tant qu'il
  respecte le contrat, sans toucher aux autres.

## Conséquences

- **Positives** : indépendance totale de développement/test/gel ; robustesse ;
  évolutivité additive ; frontière d'observation claire (les fichiers de contrat
  sont auditables).
- **Négatives / coûts** : sérialisation/désérialisation à chaque étage (coût I/O) ;
  duplication possible de primitives tant que la Fondation n'est pas adoptée
  ([[ADR-0002]]) ; discipline de versionnement des schémas.
- **Compatibilité / migration** : `schema_version` à généraliser sur les contrats
  de sortie (prérequis R-03) — additif, non bloquant.

## Alternatives étudiées

1. **Imports Python directs entre moteurs** — rejeté : couplage fort, cycles,
   tests interdépendants, gel impossible par morceaux.
2. **Base de données partagée** — rejeté : couplage par schéma central, point de
   défaillance unique, contredit la sobriété ([[SCC-DOC-0020]]).
3. **Bus mémoire in-process** — rejeté : perd la traçabilité et l'auditabilité des
   fichiers de contrat, impose un ordonnancement partagé.
4. **API réseau entre moteurs** — rejeté à ce stade : complexité opérationnelle
   sans bénéfice local.

## Impacts

- **Architecture** : principe structurant de tout le pipeline cognitif.
- **Orchestrateur** : son rôle se réduit à **passer les fichiers de contrat** d'un
  étage au suivant ([[ADR-0004]]).
- **Runtime** : n'accède aux moteurs que via l'orchestrateur, jamais par import
  direct ([[ADR-0003]]).
- **Risque** : soutient la maîtrise de RISK-01/02 (hétérogénéité d'empreintes)
  puisqu'elle reste confinée derrière les contrats.

## Références

- Constitution : Articles 3 (contrats immuables), 4 (évolutions additives), 9
  (version de schéma).
- Doctrines : [[SCC-DOC-0002]] Contrat de données · [[SCC-DOC-0003]] Aucun couplage
  direct · [[SCC-DOC-0008]] Un composant, un dépôt · [[SCC-DOC-0010]] Compatibilité
  ascendante · [[SCC-DOC-0017]] Versionnement des schémas · [[SCC-DOC-0025]]
  Tolérance en lecture, rigueur en écriture.
- Preuves : [`readiness/SCC_DEPENDENCY_MATRIX.md`](../readiness/SCC_DEPENDENCY_MATRIX.md).
- ADR liés : [[ADR-0000]], [[ADR-0002]], [[ADR-0004]].
