# ADR-0004 — Orchestrateur transverse

- **Statut** : Accepté
- **Date** : 2026-07-06
- **Décideur(s)** : Architecte principal SCC
- **Chantier** : SCC-ADR-001
- **Composants impactés** : `00_SYSTEM/orchestrator` ; les 5 moteurs (chaînés) ; runtime (consommateur)
- **Doctrines liées** : [[SCC-DOC-0002]], [[SCC-DOC-0003]], [[SCC-DOC-0005]], [[SCC-DOC-0018]]

## Contexte

Les cinq moteurs découplés ([[ADR-0001]]) doivent néanmoins produire un résultat
**de bout en bout**. Quelqu'un doit connaître l'**ordre du flux** et passer le
fichier de contrat de chaque étage au suivant — sans que les moteurs se connaissent.

## Problème

Où placer la connaissance de l'**enchaînement** (ingestion → … → raisonnement) sans
recoupler les moteurs entre eux et sans dupliquer cette logique dans chaque
consommateur (runtime, futurs clients) ?

## Décision

SCC adopte un **orchestrateur transverse** (`scc_orchestrator`), seul détenteur de
l'ordre du flux :

1. Il **localise et charge dynamiquement** les moteurs (ajout de leurs `src/` au
   chemin), sans qu'aucun moteur n'en importe un autre ([[ADR-0001]], [[SCC-DOC-0003]]).
2. Il **chaîne** les cinq étages en passant le **fichier de contrat** de l'un à
   l'autre ([[SCC-DOC-0002]]) : `index.jsonl → candidates.jsonl → memory.json →
   knowledge.json + graph.json → inférences + rapport`.
3. Il **factorise** l'enchaînement en un seul endroit ([[SCC-DOC-0005]]
   factorisation d'abord), plutôt que de le répéter chez chaque appelant.
4. Il **n'ajoute aucune logique cognitive** : il configure chaque moteur vers un
   répertoire de travail, l'appelle, transmet — séparation des responsabilités
   ([[SCC-DOC-0018]]).

## Justification

- Concentrer l'ordre du flux en **un** composant évite les divergences (deux
  appelants qui chaîneraient différemment) et sert de **point d'observation** unique
  de la chaîne complète.
- Le **chargement dynamique** préserve strictement le découplage : les moteurs
  restent ignorants les uns des autres ; l'orchestrateur ne les modifie pas.
- Cette conception a permis au Runtime de **réutiliser** l'orchestrateur au lieu de
  réimplémenter le chaînage ([[ADR-0003]]).

## Conséquences

- **Positives** : chaîne cognitive exécutable et reproductible ; un seul endroit à
  maintenir pour l'ordre du flux ; réutilisable par tout consommateur.
- **Négatives / coûts** : l'orchestrateur doit connaître la **configuration** de
  chaque moteur (couplage de configuration, assumé et localisé) ; le chargement
  dynamique dépend de l'emplacement relatif des moteurs.
- **Compatibilité / migration** : aucune ; l'ajout d'un étage se fait dans
  l'orchestrateur, additivement.

## Alternatives étudiées

1. **Chaînage répété dans chaque appelant** — rejeté : duplication et risque de
   divergence de l'ordre du flux ([[SCC-DOC-0005]]).
2. **Un moteur « chef » qui appelle les autres** — rejeté : recouplerait les
   moteurs et briserait leur symétrie ([[ADR-0001]]).
3. **Orchestrateur ajoutant de la logique métier** — rejeté : violerait la
   séparation des responsabilités ([[SCC-DOC-0018]]) et en ferait un sixième moteur
   caché.
4. **Orchestration par dépendances de paquets installés** — rejeté : imposerait un
   couplage de versions ; le chargement dynamique par `src/` garde l'indépendance.

## Impacts

- **Architecture** : établit le point de chaînage unique du pipeline.
- **Runtime** : le consomme via un pont, sans le réécrire ([[ADR-0003]]).
- **Extensibilité** : l'ajout futur d'un étage ou d'un connecteur se localise ici.

## Références

- Doctrines : [[SCC-DOC-0002]] Contrat de données · [[SCC-DOC-0003]] Aucun couplage
  direct · [[SCC-DOC-0005]] Factorisation d'abord · [[SCC-DOC-0018]] Séparation des
  responsabilités.
- Composant : `00_SYSTEM/orchestrator/` (`pipeline.py`, `bootstrap.py`).
- ADR liés : [[ADR-0000]], [[ADR-0001]], [[ADR-0003]].
