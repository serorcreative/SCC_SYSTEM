# SCC-SKILL-0023 — Assembler un contexte

| Champ | Valeur |
|-------|--------|
| **Identifiant** | SCC-SKILL-0023 |
| **Famille** | E — Raisonner |
| **Moteur(s) concerné(s)** | SCC_REASONING |
| **Niveau de maturité** | Opérationnel |
| **Version** | 1.0 |

**Objectif.** Rassembler le voisinage pertinent d'un sujet, pour éclairer une décision
ou une réponse.

**Description.** Méthode de collecte du voisinage (non dirigé) d'un nœud jusqu'à une
profondeur — le matériau qu'un raisonneur exploite autour d'un point d'ancrage.

**Capacités utilisées.** [[SCC-CAP-0033]], [[SCC-CAP-0030]].
**Doctrines concernées.** [[SCC-DOC-0029]], [[SCC-DOC-0007]].
**Prérequis.** Graphe chargé ; nœud d'ancrage identifié.
**Entrées.** Un nœud + une profondeur.
**Sorties.** L'ensemble des nœuds de contexte.

**Procédure générale.**
1. Localiser le nœud d'ancrage.
2. Parcourir le voisinage non dirigé jusqu'à la profondeur ([[SCC-CAP-0033]]).
3. Retourner l'ensemble collecté.

**Critères de réussite.** Contexte pertinent et borné ; nœuds tracés.
**Limites.** Contexte structurel (voisinage) ; pas de sélection sémantique en V1.
**Invocation (BrainAI / Agents).** `contexte(sujet, profondeur?)` → fenêtre de
contexte, notamment pour alimenter un LLM.
**Exemples d'utilisation.** Rassembler autour d'un concept le savoir connexe avant de
répondre.
