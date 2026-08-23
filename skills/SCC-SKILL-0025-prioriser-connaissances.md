# SCC-SKILL-0025 — Prioriser les connaissances

| Champ | Valeur |
|-------|--------|
| **Identifiant** | SCC-SKILL-0025 |
| **Famille** | E — Raisonner |
| **Moteur(s) concerné(s)** | SCC_REASONING |
| **Niveau de maturité** | Opérationnel |
| **Version** | 1.0 |

**Objectif.** Classer les connaissances par importance (fiabilité × centralité).

**Description.** Méthode de priorisation : score combinant confiance et centralité
dans le graphe, pour focaliser l'attention.

**Capacités utilisées.** [[SCC-CAP-0037]], [[SCC-CAP-0030]].
**Doctrines concernées.** [[SCC-DOC-0016]].
**Prérequis.** Graphe chargé.
**Entrées.** Le graphe + un nombre de résultats.
**Sorties.** Un classement pondéré des connaissances.

**Procédure générale.**
1. Calculer la centralité de chaque nœud ([[SCC-CAP-0030]]).
2. Combiner avec la confiance en un score ([[SCC-CAP-0037]]).
3. Trier et retourner le sommet du classement.

**Critères de réussite.** Classement stable et justifié (score, centralité, confiance).
**Limites.** Centralité de degré en V1 (pas de PageRank ni de récence).
**Invocation (BrainAI / Agents).** `prioriser(limite?)` → connaissances majeures ;
guide la focalisation de BrainAI.
**Exemples d'utilisation.** Mettre en avant les connaissances les plus structurantes
d'un domaine.
