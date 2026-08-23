# SCC — Modèle du graphe interrogeable (V1)

> Chantier : `SCC-GRAPH-001`. Emplacement : `01_CCSC/00_SYSTEM/graph/`.
> Version : 1.0 — 2026-07-06. Prérequis traité : **R-01** (matérialisation du
> méta-modèle en graphe interrogeable).

Ce document décrit **ce qu'est** le graphe SCC matérialisé : sa nature, ses
nœuds, ses relations, et la manière de l'interroger. Le **format des fichiers**
est spécifié dans [`SCC_GRAPH_SCHEMA.md`](SCC_GRAPH_SCHEMA.md) ; les **résultats
de construction** dans [`SCC_GRAPH_REPORT.md`](SCC_GRAPH_REPORT.md).

## 1. Nature et intention

Le méta-modèle SCC ([`../meta_model/`](../meta_model/META_MODEL.md)) définit **15
entités** et **16 relations** — mais restait **conceptuel**. Ce chantier le rend
**exploitable** : chaque élément des catalogues devient un **nœud**, chaque lien
inter-catalogue devient une **arête dirigée typée**. Le résultat est un graphe de
propriétés (property graph) sérialisé en **JSON/JSONL**, interrogeable sans base
externe, sans réseau, sans dépendance.

Principes directeurs :

- **Dérivation, pas invention** : le graphe ne crée aucun concept. Il **transforme
  les documents existants** (doctrines, capabilities, skills, workflows, agents,
  ADR, méta-modèle, readiness, moteurs, runtime, orchestrateur, fondation) en
  structure navigable. Types de nœuds et de relations = ceux du méta-modèle.
- **Déterminisme** : le graphe est reconstruit à l'identique à partir des mêmes
  sources (aucun horodatage volatil, itération triée).
- **Traçabilité** : chaque arête porte sa **provenance** (le document d'où elle est
  dérivée), épine dorsale de [[SCC-DOC-0016]].

## 2. Types de nœuds

Chaque nœud porte un `type` **issu du méta-modèle** (entités M1/M0) :

| Type de nœud | Entité méta-modèle | Origine | Identité |
|--------------|--------------------|---------|----------|
| `Doctrine` | Entité 1 | `doctrines/` | `SCC-DOC-NNNN` |
| `Capability` | Entité 2 | `capabilities/` | `SCC-CAP-NNNN` |
| `Skill` | Entité 3 | `skills/` | `SCC-SKILL-NNNN` |
| `Workflow` | Entité 4 | `workflows/` | `SCC-WF-NNNN` |
| `Agent` | Entité 5 | `agents/` | `SCC-AGENT-NNNN` |
| `ADR` | Entité 6 | `decisions/` | `ADR-NNNN` |
| `Engine` | Entité 8 (*is_a* Module) | 5 moteurs | `ENG:<NOM>` |
| `Module` | Entité 7 | fondation, orchestrateur | `MOD:<NOM>` |
| `Runtime` | Entité 10 | runtime | `RT:RUNTIME` |
| `Contract` | Entité 12 | flux cognitif | `CONTRACT:<nom>` |
| `Document` | *nœud structurel/source* | méta-modèle, readiness | `<dossier>:<fichier>` |

`Document` est le seul type **non-entité** : il matérialise les **sources
documentaires** (spécifications du méta-modèle, rapports de readiness) demandées
au périmètre du chantier. Il est explicitement **structurel** (voir §5) et n'est
pas une entité du monde SCC — il est exempté de la grammaire.

## 3. Types de relations

Toutes les arêtes sont **dirigées** et utilisent le vocabulaire **officiel** des
16 relations ([`../meta_model/RELATIONS.md`](../meta_model/RELATIONS.md)). La V1
en instancie neuf :

| Relation | Sens (Sujet → Objet) | Exemple matérialisé |
|----------|----------------------|---------------------|
| `uses` | utilisateur → utilisé | `Skill —uses→ Capability` ; `Agent —uses→ Skill` |
| `governs` | gouvernant → gouverné | `Doctrine —governs→ Skill/Agent/Workflow/…` |
| `references` | référant → référencé | `ADR —references→ Doctrine` ; `Doctrine —references→ Doctrine` |
| `orchestrates` | orchestrateur → orchestré | `Agent —orchestrates→ Workflow` ; `Runtime —orchestrates→ Engine` |
| `implements` | réalisation → abstraction | `Engine —implements→ Capability` ; `Module —implements→ Contract` |
| `consumes` | consommateur → consommé | `Engine —consumes→ Contract` |
| `produces` | producteur → produit | `Engine —produces→ Contract` |
| `depends_on` | dépendant → dépendance | `Engine —depends_on→ Contract` |
| `extends` | extension → étendu | `Skill —extends→ Skill` (composition) |

Toute relation **inverse** est navigable par simple parcours (`implements⁻¹` = « est
implémenté par », etc.), conformément au méta-modèle.

## 4. Dérivation — comment le graphe est produit

Le graphe est construit par un **dérivateur déterministe** qui lit les catalogues
et applique trois familles de règles :

1. **Nœuds** : un nœud par document d'entité (fichier `SCC-…`/`ADR-…`), plus les
   nœuds d'exécution (5 moteurs, 2 modules, 1 runtime), les nœuds de contrat du
   flux cognitif, et les nœuds documentaires (méta-modèle, readiness). Les fichiers
   d'**index** et de **template** sont **exclus** (ils ne sont pas des entités).
2. **Arêtes documentaires** : chaque lien `[[ID]]` d'un champ **étiqueté** d'un
   document produit une arête **typée par le champ** :
   - « Capacités utilisées » → `uses` (vers Capability) ;
   - « Skills utilisés / Compétences » → `uses` (vers Skill) ;
   - « Workflows exécutables » → `orchestrates` (vers Workflow) ;
   - « Doctrines liées/concernées/applicables » → `governs` (Doctrine → ce nœud) ;
   - « ADR liés » → `references` (ADR → ce nœud) ;
   - un `Skill` « utilisant » un autre `Skill` l'**étend** (`extends`).
   Les liens en **prose** (étapes de procédure) sont ignorés : seules les relations
   **déclarées en champ** sont retenues, pour un graphe typé et non bruité.
3. **Arêtes structurelles** (faits d'architecture documentés, non inventés) :
   le flux cognitif (`Engine —produces/consumes→ Contract`), l'orchestration
   (`Runtime —orchestrates→ Engine`, `Runtime —uses→ Module`), et le rattachement
   moteur↔capacité (`Engine —implements→ Capability`, lu au champ *Moteur*).

## 5. Validation et intégrité

Chaque arête est confrontée à la **grammaire des triplets** du méta-modèle (§17 de
`RELATIONS.md`). Une arête est **valide** si `(type_sujet, relation, type_objet)`
est autorisé (les relations transverses `governs`/`references` d'une Doctrine ou
d'un ADR visent toute entité). Sont signalés :

- les **relations invalides** (hors grammaire) ;
- les **cibles manquantes** (lien vers un identifiant sans nœud) ;
- les **nœuds orphelins** (degré entrant et sortant nuls).

Les nœuds `Document` sont **exemptés** de la grammaire (ce sont des sources, pas
des entités du monde).

## 6. Interroger le graphe

Sans moteur de requête, le graphe se lit directement :

- **Voisinage d'un nœud** : `SCC_GRAPH_INDEX.json → adjacency[<id>]` donne les
  arêtes entrantes/sortantes d'un nœud.
- **Filtrer par type/relation** : parcourir `SCC_GRAPH_EDGES.jsonl` (un objet JSON
  par ligne) ou `NODES.jsonl` et filtrer sur `type`/`relation`.
- **Questions types** :
  - *Quelles doctrines gouvernent l'Agent X ?* → arêtes `governs` de cible `X`.
  - *Quels skills réalisent la Capability C ?* → arêtes `uses` vers `C` depuis des
    `Skill`.
  - *De quel ADR relève une décision ?* → arêtes `references` depuis les `ADR`.
  - *Quel moteur produit le contrat `knowledge.json` ?* → arête `produces`.

## 7. Portée de la V1 et évolutions

- **V1 (ce chantier)** : property graph **JSON/JSONL** dérivé des wikilinks et du
  squelette d'architecture. Pas de base, pas de Neo4j, pas de RDF, pas d'API.
- **Évolutions possibles** (hors périmètre, à encadrer par ADR) : expansion des
  références « par plage » (R-04), estampillage `schema_version` (R-03), export
  optionnel vers un moteur de graphe, requêtes paramétrées. Le format JSONL est
  volontairement **portable** vers ces cibles sans réécriture du modèle.

## Références

- Méta-modèle : [`../meta_model/META_MODEL.md`](../meta_model/META_MODEL.md),
  [`ENTITIES.md`](../meta_model/ENTITIES.md), [`RELATIONS.md`](../meta_model/RELATIONS.md),
  [`GRAPH_MODEL.md`](../meta_model/GRAPH_MODEL.md).
- Décision cadre : [`../decisions/ADR-0006-meta-model-officiel.md`](../decisions/ADR-0006-meta-model-officiel.md).
- Prérequis : [`../readiness/SCC_READINESS_REPORT.md`](../readiness/SCC_READINESS_REPORT.md) (R-01).
- Doctrines : [[SCC-DOC-0016]] Traçabilité complète · [[SCC-DOC-0004]] Architecture
  avant implémentation · [[SCC-DOC-0002]] Contrat de données.
