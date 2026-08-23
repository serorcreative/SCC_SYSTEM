# SCC-CAP-0049 — Contrats de données inter-modules

| Champ | Valeur |
|-------|--------|
| **Identifiant** | SCC-CAP-0049 |
| **Catégorie** | H — Assurance & Gouvernance |
| **Moteur(s) concerné(s)** | Transverse (tous) |
| **Niveau de maturité** | Stable (V1) |
| **Statut** | Disponible |
| **Version** | 1.0 |

**Objectif.** Faire communiquer les composants par des formats stables et tolérants.

**Description.** SCC échange exclusivement via des fichiers de contrat documentés
(`index.jsonl`, `candidates.jsonl`, `memory.json`, `knowledge.json`, `graph.json`),
reconstruits par des lecteurs tolérants. C'est le fondement du découplage.

**Entrées.** La sortie de contrat d'un composant amont.
**Sorties.** Une entrée exploitable par le composant aval.
**Contrats de données utilisés.** Tous les contrats d'échange SCC.
**Prérequis.** Format documenté et estampillé.
**Dépendances.** Familles A→E.
**Limitations.** Contrats par fichiers en V1 (pas de bus/flux temps réel).
**Composants consommateurs.** Tous ; en cible : Workflows, `08_API`, BrainAI.
**Doctrines liées.** [[SCC-DOC-0002]], [[SCC-DOC-0003]], [[SCC-DOC-0025]].
**ADR liés.** Aucun à ce jour.
**Exemples d'utilisation.** Brancher un nouveau consommateur sur `knowledge.json`
sans connaître le code de KNOWLEDGE.
