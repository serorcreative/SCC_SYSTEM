# SCC — Métamodèle officiel

> Grammaire officielle du cerveau de Seror Créative Core. Réf. chantier :
> `SCC-CORE-META-MODEL-001`. Emplacement : `01_CCSC/00_SYSTEM/meta_model/`.
> Version : 1.0 — 2026-07-06.

Le **métamodèle** décrit les **entités fondamentales** de SCC et les **relations
autorisées** entre elles. C'est la **grammaire** qui rend l'écosystème
compréhensible, navigable et exploitable par une machine. Il sert de base directe :

- à l'**API SCC** (contrats d'exposition) ;
- au **Runtime BrainAI** (modèle du monde à orchestrer) ;
- au **raisonnement** (types de nœuds et d'arêtes) ;
- à la **navigation dans le graphe de connaissances**.

Documents de ce corpus :

| Document | Rôle |
|----------|------|
| `META_MODEL.md` (ce document) | vue d'ensemble, niveaux, principes |
| [`ENTITIES.md`](ENTITIES.md) | les entités officielles et leur taxonomie |
| [`RELATIONS.md`](RELATIONS.md) | les relations officielles + grammaire des triplets |
| [`GRAPH_MODEL.md`](GRAPH_MODEL.md) | graphe conceptuel, navigation, traçabilité, propagation |
| [`META_MODEL_EXAMPLES.md`](META_MODEL_EXAMPLES.md) | exemples concrets ancrés dans les catalogues |

---

## 1. Niveaux de modélisation (type MOF)

SCC se décrit sur quatre niveaux, du plus abstrait au plus concret :

| Niveau | Nom | Contenu | Exemple |
|--------|-----|---------|---------|
| **M3** | Méta-méta | les gabarits qui définissent la forme d'une fiche | `SKILL_TEMPLATE.md`, `AGENT_TEMPLATE.md` |
| **M2** | **Métamodèle** | **types d'entités et de relations** (ce chantier) | l'entité *Skill*, la relation *uses* |
| **M1** | Modèles (catalogues) | les entrées catalogues concrètes | `SCC-SKILL-0021`, `SCC-CAP-0032` |
| **M0** | Instances (runtime) | les données produites à l'exécution | `mem_abc123`, une inférence, un rapport de run |

Le métamodèle (M2) est le **contrat de structure** : il dit *quels types de
choses existent* et *comment ils peuvent se relier*. Les catalogues (M1) en sont
des instances ; les données runtime (M0) instancient les contrats.

## 2. Les entités officielles (résumé)

Quinze entités, détaillées dans [`ENTITIES.md`](ENTITIES.md) :

**Doctrine · Capability · Skill · Workflow · Agent · Engine · Contract ·
Data Object · Report · ADR · Project · Module · API · Runtime · BrainAI**

Taxonomie principale (relations `is_a`) :
- **Engine** *is_a* **Module** (un moteur est un module) ;
- **BrainAI** *is_a* **Runtime** (et incarne un ou plusieurs **Agent**) ;
- **Data Object** *conforms_to* **Contract** (une instance respecte un contrat).

## 3. Les relations officielles (résumé)

Seize relations dirigées, détaillées dans [`RELATIONS.md`](RELATIONS.md) :

`uses` · `implements` · `depends_on` · `orchestrates` · `consumes` · `produces` ·
`validates` · `governs` · `creates` · `extends` · `references` · `supersedes` ·
`requires` · `incarnates` · `exposes` · `derives_from`

(les treize demandées + trois ajouts d'architecte : `incarnates`, `exposes`,
`derives_from`).

## 4. La grammaire

Le métamodèle n'autorise pas n'importe quel triplet. Une **relation** ne relie que
des **types d'entités précis** : `Skill —uses→ Capability` est valide,
`Capability —uses→ Skill` ne l'est pas. L'ensemble des **triplets autorisés**
`(Sujet, relation, Objet)` constitue la grammaire — la liste de production figure
dans [`RELATIONS.md`](RELATIONS.md) §Grammaire.

## 5. Principes du métamodèle

1. **Identité universelle.** Toute entité porte un identifiant conforme à
   SCC_IDENTIFIER (`<prefix>_<…>` ou un identifiant de catalogue `SCC-XXX-NNNN`).
2. **Statut & version.** Toute entité porte un statut (cycle de vie SCC_STATUS) et
   une version — le graphe est *versionné et daté*.
3. **Traçabilité obligatoire** ([[SCC-DOC-0016]]). Toute arête est une trace ; le
   lignage (`derives_from`) remonte de toute donnée à sa source.
4. **Immuabilité additive** ([[SCC-DOC-0004]], [[SCC-DOC-0019]]). Les types
   n'évoluent que par ajout ; une rupture change la version du métamodèle et exige
   un ADR.
5. **Gouvernance dans le graphe** ([[SCC-DOC-0015]]). Les `Doctrine`, `ADR` et
   règles de gouvernance sont des **nœuds** reliés par `governs` : la norme est
   *dans* le modèle, pas à côté.
6. **Garde-fou humain.** Le métamodèle décrit ce qui *peut* être relié ; il ne
   supprime aucun contrôle : les actions T3 (voir modèle d'Agents) restent soumises
   à validation humaine.

## 6. Exploitation par BrainAI

Le métamodèle est le **modèle du monde** de BrainAI. Grâce à lui, BrainAI peut :
- **interroger** (« quels Skills implémentent cette Capability ? », « quel Agent
  peut exécuter ce Workflow ? », « quelle est la provenance de cette réponse ? ») ;
- **planifier** (composer un Workflow à partir de Skills reliés à des Capabilities) ;
- **agir** (invoquer des Agents), tout en respectant les arêtes `governs` et le
  garde-fou T3 ;
- **tracer** (suivre `derives_from` et `produces` pour justifier toute conclusion).

Voir [`GRAPH_MODEL.md`](GRAPH_MODEL.md) pour les règles de navigation, de
traçabilité et de propagation.
