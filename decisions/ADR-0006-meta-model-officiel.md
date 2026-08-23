# ADR-0006 — Meta Model officiel

- **Statut** : Accepté
- **Date** : 2026-07-06
- **Décideur(s)** : Architecte principal SCC
- **Chantier** : SCC-ADR-001 (formalise `SCC-CORE-META-MODEL-001`)
- **Composants impactés** : `00_SYSTEM/meta_model` ; catalogues (doctrines, capabilities, skills, workflows, agents) ; futur graphe (R-01)
- **Doctrines liées** : [[SCC-DOC-0004]], [[SCC-DOC-0008]], [[SCC-DOC-0016]], [[SCC-DOC-0017]]

## Contexte

SCC manipule de nombreux concepts (doctrines, capabilities, skills, workflows,
agents, moteurs, jobs, events…) reliés entre eux. Sans **modèle explicite du
monde**, ces relations restent implicites, non vérifiables et non navigables — un
obstacle direct au raisonnement automatique et à BrainAI.

## Problème

Comment définir, de manière **officielle et vérifiable**, *quelles entités*
existent dans SCC et *quelles relations* sont permises entre elles, afin que
l'écosystème soit cohérent aujourd'hui et navigable par une machine demain ?

## Décision

SCC adopte un **méta-modèle officiel** (`00_SYSTEM/meta_model`) :

1. **15 entités** et **16 relations**, avec une **grammaire complète** des triplets
   autorisés (quelles relations relient quelles entités).
2. Structuré en couches de type MOF (M3/M2/M1/M0) : le méta-modèle décrit le
   *langage* du système, les catalogues en sont les *instances*.
3. Ancré sur les **identifiants stables** des catalogues (`SCC-DOC-NNNN`,
   `SCC-AGENT-NNNN`, etc.), garants de la traçabilité ([[SCC-DOC-0016]]) et de la
   navigabilité.
4. **Documenté avant matérialisation** ([[SCC-DOC-0004]] architecture avant
   implémentation) : le modèle est **conceptuel** à ce stade ; sa matérialisation
   en **graphe interrogeable** est un prérequis distinct (R-01), à réaliser sous son
   propre ADR.
5. **Versionnable** ([[SCC-DOC-0017]]) : toute évolution du méta-modèle suit une
   version de schéma et un ADR.

## Justification

- Un **modèle du monde explicite** est la condition d'un raisonnement fiable : il
  rend les relations vérifiables (l'audit a pu contrôler 138 références croisées,
  0 brisée restante) et la structure auditable.
- **Séparer le concept de sa matérialisation** évite de figer prématurément une
  implémentation de graphe : on stabilise d'abord le langage, on matérialise ensuite
  (R-01), sans réécrire le concept.
- Les **identifiants stables** offrent des points d'ancrage durables pour dériver le
  graphe et pour que BrainAI navigue l'écosystème.

## Conséquences

- **Positives** : cohérence formelle de l'écosystème ; base d'un graphe
  interrogeable ; vérifiabilité des références ; socle du raisonnement de BrainAI.
- **Négatives / coûts** : tant que le graphe n'est pas matérialisé, la navigation
  automatique reste indisponible (W-1/GAP-01) ; certaines références « par plage »
  dans les Agents restent à expanser avant matérialisation (W-3/R-04).
- **Compatibilité / migration** : la matérialisation (R-01) sera **dérivée** du
  modèle conceptuel, sans le contredire.

## Alternatives étudiées

1. **Pas de méta-modèle, relations implicites** — rejeté : incohérences
   indétectables, navigation impossible, raisonnement non fiable.
2. **Matérialiser directement un graphe sans modèle conceptuel** — rejeté : fige
   une implémentation avant d'avoir stabilisé le langage ([[SCC-DOC-0004]]).
3. **Ontologie standard externe** (import d'un vocabulaire tiers) — rejeté à ce
   stade : dépendance externe et sur-généralité contraires à la sobriété SCC
   ([[SCC-DOC-0020]]).
4. **Modèle sans identifiants stables** — rejeté : casserait la traçabilité et la
   navigabilité ([[SCC-DOC-0016]]).

## Impacts

- **Architecture** : fournit le langage commun de description de SCC.
- **Prérequis R-01** : ce ADR **cadre** la future matérialisation en graphe
  interrogeable (à acter par un ADR dédié le moment venu).
- **BrainAI** : constitue le « modèle du monde » sur lequel s'appuiera l'intelligence
  ([[ADR-0007]]).

## Références

- Méta-modèle : [`meta_model/META_MODEL.md`](../meta_model/META_MODEL.md),
  [`ENTITIES.md`](../meta_model/ENTITIES.md), [`RELATIONS.md`](../meta_model/RELATIONS.md),
  [`GRAPH_MODEL.md`](../meta_model/GRAPH_MODEL.md), [`META_MODEL_EXAMPLES.md`](../meta_model/META_MODEL_EXAMPLES.md).
- Doctrines : [[SCC-DOC-0004]] Architecture avant implémentation · [[SCC-DOC-0008]]
  Un composant, un dépôt · [[SCC-DOC-0016]] Traçabilité complète · [[SCC-DOC-0017]]
  Versionnement des schémas.
- Revue : [`readiness/SCC_GAP_ANALYSIS.md`](../readiness/SCC_GAP_ANALYSIS.md) (GAP-01/02, R-01).
- ADR liés : [[ADR-0000]], [[ADR-0007]].
