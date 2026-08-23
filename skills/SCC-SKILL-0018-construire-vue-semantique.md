# SCC-SKILL-0018 — Construire la vue sémantique

| Champ | Valeur |
|-------|--------|
| **Identifiant** | SCC-SKILL-0018 |
| **Famille** | D — Consolider |
| **Moteur(s) concerné(s)** | SCC_KNOWLEDGE |
| **Niveau de maturité** | Opérationnel |
| **Version** | 1.0 |

**Objectif.** Produire le graphe reliant les connaissances, prêt pour le raisonnement.

**Description.** Méthode de génération du graphe sémantique : nœuds, arêtes explicites
et dérivées (tags partagés), regroupements par domaine et index par tag.

**Capacités utilisées.** [[SCC-CAP-0027]], [[SCC-CAP-0026]].
**Doctrines concernées.** [[SCC-DOC-0016]], [[SCC-DOC-0029]].
**Prérequis.** Connaissance consolidée + relations structurées.
**Entrées.** La base de connaissance.
**Sorties.** Un graphe sémantique (`graph.json`).

**Procédure générale.**
1. Reprendre les entrées et leurs relations explicites ([[SCC-CAP-0026]]).
2. Dériver des arêtes par tags significatifs (bruit filtré).
3. Construire regroupements par domaine et index par tag ([[SCC-CAP-0027]]) ; exporter.

**Critères de réussite.** Graphe cohérent (nœuds = entrées) ; arêtes explicites +
dérivées ; export exploitable par le raisonnement.
**Limites.** Arêtes dérivées par tags ; pas de similarité sémantique en V1.
**Invocation (BrainAI / Agents).** intégré à `consolider` ; `exporter_graphe()`.
**Exemples d'utilisation.** Fournir au raisonnement un graphe concepts/projets/
doctrines.
