# SCC — Modèle de graphe

> Partie du métamodèle SCC (M2). Réf. chantier : `SCC-CORE-META-MODEL-001`.
> Version : 1.0 — 2026-07-06. Voir [`META_MODEL.md`](META_MODEL.md),
> [`ENTITIES.md`](ENTITIES.md), [`RELATIONS.md`](RELATIONS.md).

Ce document décrit **le graphe SCC** : sa structure, ses règles de **navigation**,
de **traçabilité** et de **propagation**, ses **contraintes d'intégrité**, et son
**exploitation par BrainAI**. Le graphe est la représentation unifiée du cerveau :
tout ce que SCC connaît et sait faire y est un **nœud** ; toute relation officielle
y est une **arête dirigée**.

---

## 1. Structure

- **Nœud** = une instance d'entité (M1 ou M0), typée par son entité
  ([`ENTITIES.md`](ENTITIES.md)).
- **Arête** = une instance de relation officielle, dirigée et typée
  ([`RELATIONS.md`](RELATIONS.md)).
- **Attributs de nœud** (alignés SccObject) : `id`, `type`, `status`, `version`,
  `confidence` (le cas échéant), `metadata`, `schema_version`.
- **Attributs d'arête** : `type` (relation), `direction`, `weight`/`origin` (le cas
  échéant), `created_at`.

Le graphe est **hétérogène** (plusieurs types de nœuds), **dirigé**, **versionné**
et **daté**. Il superpose trois strates :
1. **Savoir** (M1) : Doctrine, Capability, Skill, Workflow, Agent, ADR — la grammaire
   vivante.
2. **Système** (M1) : Module, Engine, Contract, API, Runtime, BrainAI, Project.
3. **Données** (M0) : Data Object, Report — les instances runtime.

```
        gouverne
Doctrine ─────────────▶ (toute entité)
   ▲                         │ implements / uses
   │ references              ▼
  ADR ──supersedes──▶ ADR   Capability ◀─implements─ Engine ─is_a─▶ Module
                             ▲  ▲                         │consumes/produces
                       uses  │  │ uses                    ▼
                     Skill ──┘  └── Workflow ──orchestrates──▶ Skill
                       ▲                         ▲
                  uses │                    orchestrates
                     Agent ◀──incarnates── BrainAI ─is_a─▶ Runtime
                                                    │ orchestrates
                                                    ▼
                          Data Object ──derives_from──▶ Data Object  (provenance)
```

## 2. Règles de navigation

Toute arête est **bidirectionnellement navigable** : chaque relation `r` possède son
inverse `r⁻¹`.

| Question | Chemin de navigation |
|----------|----------------------|
| Quels Skills réalisent une Capability ? | `Capability —implements⁻¹→ Skill` |
| Quel moteur fournit une Capability ? | `Capability —implements⁻¹→ Engine` |
| Quels Workflows utilisent un Skill ? | `Skill —uses⁻¹→ Workflow` |
| Quel Agent peut exécuter un Workflow ? | `Workflow —orchestrates⁻¹→ Agent` |
| Quelles doctrines gouvernent un Module ? | `Module —governs⁻¹→ Doctrine` |
| Quels contrats un Engine consomme/produit ? | `Engine —consumes/produces→ Contract` |

**Composition** : la navigation se compose. Exemple (planification d'une réponse) :
`Workflow(WF-0002) —uses→ Skill —uses→ Capability —implements⁻¹→ Engine`.

## 3. Règles de traçabilité

La traçabilité repose sur trois familles d'arêtes : `derives_from` (données),
`produces`/`consumes` (flux), `governs`/`references` (norme).

- **Lignage de donnée** : depuis tout `Data Object`, suivre `derives_from*`
  (fermeture transitive) mène jusqu'à la **source brute**. Toute conclusion est
  ainsi **justifiable** ([[SCC-DOC-0016]]).
- **Lignage de flux** : `Contract —produces⁻¹→ Engine` puis
  `Engine —consumes→ Contract` reconstituent le parcours d'un artefact à travers les
  moteurs.
- **Lignage normatif** : depuis toute entité, `governs⁻¹` liste les Doctrines/ADR
  qui la régissent ; `references*` explore le voisinage documentaire.

**Invariant** : aucune conclusion (réponse, inférence) n'est valide sans un chemin
de traçabilité jusqu'à une source. Une arête `derives_from` manquante est une
**anomalie** (voir §5).

## 4. Règles de propagation

Certaines propriétés se **propagent** le long des arêtes :

| Propriété | Arête | Règle de propagation |
|-----------|-------|----------------------|
| **Confiance** | `derives_from` | se combine par **produit** le long de la chaîne (décroissante) ; agrégée par **maximum** entre sources équivalentes (conventions Fondation). |
| **Dépréciation** | `supersedes` | si A supersedes B, B devient `deprecated` ; les `consumes/uses` de B sont **signalés** pour migration. |
| **Incompatibilité** | `depends_on` / `consumes` | si un Contract change de **majeur**, tous ses consommateurs doivent **revalider** la compatibilité ([[SCC-DOC-0010]]). |
| **Gouvernance** | `governs` + `is_a` | une Doctrine qui gouverne une entité gouverne ses **sous-types** (Engine hérite des règles de Module). |
| **Invalidation** | `derives_from⁻¹` | si une source est invalidée/archivée, ses dérivés sont **marqués à revoir** (jamais supprimés). |

La propagation **n'agit jamais en silence** : elle **signale** et **trace** ; les
décisions qui en découlent (migration, dépréciation) suivent leurs Workflows et
leurs points de contrôle humains.

## 5. Contraintes d'intégrité

Le graphe est valide s'il respecte :

1. **Acyclicité** de `depends_on` entre Modules ([[SCC-DOC-0003]]).
2. **Inversion de dépendance** : la Fondation n'a **aucune** arête `depends_on` vers
   un Module ([[SCC-DOC-0001]]).
3. **Grammaire** : toute arête est un triplet autorisé ([`RELATIONS.md`](RELATIONS.md) §17).
4. **Provenance présente** : tout `Data Object` non-source a au moins un
   `derives_from`.
5. **Contrats résolus** : tout `Data Object` `conforms_to` un `Contract` existant et
   compatible.
6. **Pas d'auto-`supersedes`** ; l'élément remplacé est conservé (archive).
7. **Consommation en lecture seule** : un `consumes` n'entraîne aucune écriture chez
   la cible ([[SCC-DOC-0007]]).
8. **Garde-fou T3** : aucune arête `creates`/`supersedes`/`exposes` à effet externe
   (publication, passage public…) n'est franchie sans **validation humaine**.

## 6. Exploitation par BrainAI

Le graphe est le **modèle du monde** de BrainAI. Il l'exploite en quatre modes :

- **Interroger** : parcourir le graphe pour répondre à « quels Skills / quel Agent /
  quelle provenance ? » (navigation §2).
- **Planifier** : composer un Workflow en assemblant des Skills reliés aux
  Capabilities requises, et vérifier via `requires`/`depends_on` que les
  préconditions sont satisfaites.
- **Agir** : `incarnates` un Agent, puis `orchestrates` des Workflows — en respectant
  les arêtes `governs`, les vetos et le garde-fou T3.
- **Justifier** : produire, pour toute conclusion, le sous-graphe `derives_from*` +
  `references` qui la fonde (traçabilité §3).

BrainAI traite les arêtes `governs` comme des **contraintes dures** : il ne planifie
jamais une action qui violerait une Doctrine, un ADR ou la Constitution, et il
s'arrête au **point de contrôle humain** pour toute action T3.

## 7. Vers une matérialisation

Ce modèle est **conceptuel** (aucun code). Une matérialisation future (graphe de
propriétés, RDF, ou index dérivé des catalogues `00_SYSTEM/`) fera l'objet d'un
chantier dédié, encadré par un ADR. Les identifiants stables des catalogues
(`SCC-DOC/CAP/SKILL/WF/AGENT-NNNN`) et les contrats de la Fondation en constituent
déjà les **clés de nœuds** naturelles.
