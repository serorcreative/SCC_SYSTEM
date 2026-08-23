# SCC-CAP-0011 — Création d'objets cognitifs

| Champ | Valeur |
|-------|--------|
| **Identifiant** | SCC-CAP-0011 |
| **Catégorie** | B — Structuration cognitive |
| **Moteur(s) concerné(s)** | SCC_INGESTION |
| **Niveau de maturité** | Stable (V1) |
| **Statut** | Disponible |
| **Version** | 1.0 |

**Objectif.** Assembler contenu, fragments et classification en objets cognitifs
indexables.

**Description.** SCC produit l'unité de valeur de l'ingestion : un objet cognitif
normalisé (titre, contenu, tags, empreinte, provenance) que les couches supérieures
consomment.

**Entrées.** Document + fragments + classification.
**Sorties.** Objets cognitifs indexés (`index.jsonl`).
**Contrats de données utilisés.** `CognitiveObject` → `index.jsonl`.
**Prérequis.** Découpage et classification réalisés.
**Dépendances.** [[SCC-CAP-0009]], [[SCC-CAP-0010]].
**Limitations.** Un objet par document en V1.
**Composants consommateurs.** SCC_EXTRACTION ; en cible : tout consommateur de
l'index d'ingestion.
**Doctrines liées.** [[SCC-DOC-0002]], [[SCC-DOC-0016]].
**ADR liés.** Aucun à ce jour.
**Exemples d'utilisation.** Produire l'`index.jsonl` consommé par l'extraction.
