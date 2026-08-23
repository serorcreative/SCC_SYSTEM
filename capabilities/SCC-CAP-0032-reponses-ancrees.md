# SCC-CAP-0032 — Réponses ancrées

| Champ | Valeur |
|-------|--------|
| **Identifiant** | SCC-CAP-0032 |
| **Catégorie** | E — Raisonnement & Inférence |
| **Moteur(s) concerné(s)** | SCC_REASONING |
| **Niveau de maturité** | Stable (V1) |
| **Statut** | Disponible |
| **Version** | 1.0 |

**Objectif.** Répondre à une requête en citant les connaissances sources.

**Description.** SCC apparie une requête aux nœuds du graphe (appariement lexical
pondéré par la confiance) et retourne des réponses **citées** (entrée de
connaissance + provenance mémoire) avec une chaîne de raisonnement.

**Entrées.** Une requête + le graphe.
**Sorties.** Réponses classées, avec citations et chaîne.
**Contrats de données utilisés.** `Answer` (avec `citations`, `chain`).
**Prérequis.** Graphe chargé.
**Dépendances.** [[SCC-CAP-0030]], [[SCC-CAP-0034]].
**Limitations.** Appariement lexical, pas génératif ni vectoriel en V1 ; **rien
n'est affirmé sans citation**.
**Composants consommateurs.** Applications de Q&A ; en cible : RAG ancré BrainAI.
**Doctrines liées.** [[SCC-DOC-0016]], [[SCC-DOC-0029]], [[SCC-DOC-0007]].
**ADR liés.** Aucun à ce jour.
**Exemples d'utilisation.** « Quelle base de données ? » → réponse citant l'entrée
et sa source mémoire.
