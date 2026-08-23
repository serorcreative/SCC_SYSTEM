# SCC — Schéma des données du graphe (V1)

> Chantier : `SCC-GRAPH-001`. Version : 1.0 — 2026-07-06.
> Spécifie le **format** des artefacts du graphe. Le **modèle** conceptuel est
> décrit dans [`SCC_GRAPH_MODEL.md`](SCC_GRAPH_MODEL.md).

Tous les artefacts sont en **JSON/JSONL**, UTF-8, sans dépendance. Convention SCC :
tolérance en lecture, rigueur en écriture ([[SCC-DOC-0025]]).

## 1. Fichiers produits

| Fichier | Format | Contenu |
|---------|--------|---------|
| `SCC_GRAPH_NODES.jsonl` | JSONL | un nœud par ligne |
| `SCC_GRAPH_EDGES.jsonl` | JSONL | une arête par ligne |
| `SCC_GRAPH_INDEX.json` | JSON | résumé, histogrammes, adjacence, anomalies |
| `SCC_GRAPH_MODEL.md` | Markdown | modèle conceptuel |
| `SCC_GRAPH_SCHEMA.md` | Markdown | ce document |
| `SCC_GRAPH_REPORT.md` | Markdown | rapport de construction |

## 2. Nœud (`SCC_GRAPH_NODES.jsonl`)

```json
{
  "id": "SCC-CAP-0001",
  "type": "Capability",
  "label": "SCC-CAP-0001 — Ingestion multi-sources",
  "catalog": "capabilities",
  "source": "00_SYSTEM/capabilities/SCC-CAP-0001-ingestion-multi-sources.md",
  "degree_in": 6,
  "degree_out": 3
}
```

| Champ | Type | Description |
|-------|------|-------------|
| `id` | string | identifiant unique et stable (voir §5). |
| `type` | string | type méta-modèle : `Doctrine`, `Capability`, `Skill`, `Workflow`, `Agent`, `ADR`, `Engine`, `Module`, `Runtime`, `Contract`, `Document`. |
| `label` | string | titre lisible (titre H1 du document, ou libellé synthétique). |
| `catalog` | string | catalogue/source d'origine (`doctrines`, `engines`, `contracts`, `meta_model`…). |
| `source` | string | chemin du document ou du composant d'origine (traçabilité). |
| `degree_in` / `degree_out` | int | degré entrant / sortant (calculé). |

## 3. Arête (`SCC_GRAPH_EDGES.jsonl`)

```json
{
  "source": "SCC-DOC-0016",
  "relation": "governs",
  "target": "SCC-AGENT-0006",
  "origin": "documentary",
  "directed": true,
  "provenance": ["00_SYSTEM/agents/SCC-AGENT-0006-ingestion.md"],
  "valid": true,
  "invalid_reason": ""
}
```

| Champ | Type | Description |
|-------|------|-------------|
| `source` | string | `id` du nœud sujet. |
| `relation` | string | l'une des 16 relations officielles (V1 : `uses`, `governs`, `references`, `orchestrates`, `implements`, `consumes`, `produces`, `depends_on`, `extends`). |
| `target` | string | `id` du nœud objet. |
| `origin` | string | `documentary` (dérivée d'un lien de document) ou `structural` (squelette d'architecture). |
| `directed` | bool | toujours `true` (graphe dirigé). |
| `provenance` | string[] | document(s)/fait(s) d'où l'arête est dérivée. |
| `valid` | bool | conforme à la grammaire du méta-modèle. |
| `invalid_reason` | string | vide si valide ; sinon `hors_grammaire(...)`, `cible_absente`, `source_absente`. |

Unicité : une arête est unique pour le triplet `(source, relation, target)` ; les
provenances multiples sont **fusionnées** dans `provenance`.

## 4. Index (`SCC_GRAPH_INDEX.json`)

```json
{
  "graph": "SCC", "version": "1.0", "generated": "2026-07-06",
  "chantier": "SCC-GRAPH-001",
  "counts": { "nodes": 197, "edges": 930, "edges_valid": 930,
              "edges_invalid": 0, "dangling_targets": 0, "orphans": 4 },
  "node_types": { "Capability": 53, "Skill": 42, "...": 0 },
  "relation_types": { "governs": 364, "uses": 294, "...": 0 },
  "catalogs": { "...": 0 },
  "edge_origins": { "documentary": 863, "structural": 67 },
  "orphans": ["meta_model:ENTITIES.md", "..."],
  "invalid_edges": [ { "source": "...", "relation": "...", "target": "...",
                       "reason": "...", "provenance": ["..."] } ],
  "adjacency": {
    "SCC-CAP-0001": {
      "type": "Capability",
      "out": ["uses→SCC-CAP-0002"],
      "in": ["SCC-SKILL-0001→uses", "ENG:INGESTION→implements"]
    }
  }
}
```

- `counts` : cardinaux globaux et compteurs d'anomalies.
- `node_types` / `relation_types` / `catalogs` / `edge_origins` : histogrammes triés.
- `orphans` : nœuds de degré total nul.
- `invalid_edges` : liste exhaustive des arêtes hors grammaire ou à cible absente.
- `adjacency` : pour chaque nœud, ses arêtes entrantes/sortantes (navigation directe).

## 5. Conventions d'identifiants

| Famille | Motif | Exemple |
|---------|-------|---------|
| Entités de catalogue | `SCC-<TYPE>-NNNN` / `ADR-NNNN` | `SCC-WF-0001`, `ADR-0003` |
| Moteur | `ENG:<NOM>` | `ENG:REASONING` |
| Module | `MOD:<NOM>` | `MOD:FOUNDATION` |
| Runtime | `RT:<NOM>` | `RT:RUNTIME` |
| Contrat | `CONTRACT:<nom>` | `CONTRACT:knowledge.json` |
| Document source | `<dossier>:<fichier>` | `readiness:SCC_RISKS.md` |

Les identifiants d'entités reprennent **tels quels** ceux des catalogues (stabilité
et traçabilité) ; les identifiants synthétiques (`ENG:`, `MOD:`, `RT:`, `CONTRACT:`)
sont préfixés pour éviter toute collision.

## 6. Règles de validation (grammaire)

Une arête `(S, r, O)` est valide si `(type(S), r, type(O))` figure dans la
grammaire du méta-modèle ([`../meta_model/RELATIONS.md`](../meta_model/RELATIONS.md) §17),
avec deux règles transverses : une **Doctrine** ou un **ADR** peut `governs`/
`references` **toute** entité. Les nœuds `Document` sont exemptés (sources, non
entités). Toute arête non conforme est **conservée** mais marquée `valid=false`
avec un `invalid_reason` — le graphe **signale** les anomalies, il ne les masque pas.

## 7. Reproductibilité

Le graphe est **déterministe** : mêmes sources ⇒ mêmes fichiers (itération triée,
aucun horodatage volatil dans les données ; seul `generated` porte la date de
chantier). Aucune donnée RAW, aucun export utilisateur/OpenAI n'entre dans le
graphe (uniquement des documents de spécification et de catalogue).

## Références

- Modèle : [`SCC_GRAPH_MODEL.md`](SCC_GRAPH_MODEL.md).
- Grammaire : [`../meta_model/RELATIONS.md`](../meta_model/RELATIONS.md) §17.
- Doctrines : [[SCC-DOC-0002]] Contrat de données · [[SCC-DOC-0017]] Versionnement
  des schémas · [[SCC-DOC-0025]] Tolérance en lecture, rigueur en écriture.
