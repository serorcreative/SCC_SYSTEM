# SCC-SKILL-0021 — Répondre avec citations

| Champ | Valeur |
|-------|--------|
| **Identifiant** | SCC-SKILL-0021 |
| **Famille** | E — Raisonner |
| **Moteur(s) concerné(s)** | SCC_REASONING |
| **Niveau de maturité** | Opérationnel |
| **Version** | 1.0 |

**Objectif.** Répondre à une question en citant les connaissances sources.

**Description.** Méthode de Q&A ancrée : appariement de la requête au graphe,
sélection des meilleures entrées, réponse avec citations et chaîne de raisonnement.

**Capacités utilisées.** [[SCC-CAP-0032]], [[SCC-CAP-0034]], [[SCC-CAP-0030]].
**Doctrines concernées.** [[SCC-DOC-0016]], [[SCC-DOC-0029]], [[SCC-DOC-0007]].
**Prérequis.** Graphe de connaissance chargé.
**Entrées.** Une requête + une limite de résultats.
**Sorties.** Des réponses classées, citées, avec chaîne.

**Procédure générale.**
1. Charger le graphe (lecture seule).
2. Apparier la requête aux nœuds et scorer ([[SCC-CAP-0032]]).
3. Construire pour chaque réponse ses citations et sa chaîne ([[SCC-CAP-0034]]).

**Critères de réussite.** Chaque réponse **citée** (connaissance + provenance) ;
aucune affirmation sans source ; réponses ordonnées par pertinence.
**Limites.** Appariement lexical (pas génératif ni vectoriel) en V1.
**Invocation (BrainAI / Agents).** `répondre(question, limite?)` → réponses citées.
Base directe du **RAG ancré** de BrainAI.
**Exemples d'utilisation.** « Quelle base de données ? » → réponse citant l'entrée
et sa source mémoire.
