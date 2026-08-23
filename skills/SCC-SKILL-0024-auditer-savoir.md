# SCC-SKILL-0024 — Auditer le savoir (lacunes & contradictions)

| Champ | Valeur |
|-------|--------|
| **Identifiant** | SCC-SKILL-0024 |
| **Famille** | E — Raisonner |
| **Moteur(s) concerné(s)** | SCC_REASONING |
| **Niveau de maturité** | Opérationnel |
| **Version** | 1.0 |

**Objectif.** Diagnostiquer l'état du savoir : ce qui manque et ce qui se contredit.

**Description.** Méthode d'audit combinant détection de lacunes (isolés, relations
pendantes, faible confiance) et de contradictions (relations `contradicts`,
supersession mutuelle).

**Capacités utilisées.** [[SCC-CAP-0035]], [[SCC-CAP-0036]], [[SCC-CAP-0030]].
**Doctrines concernées.** [[SCC-DOC-0016]], [[SCC-DOC-0030]].
**Prérequis.** Graphe chargé.
**Entrées.** Le graphe de connaissance.
**Sorties.** Une liste de lacunes + une liste de contradictions, tracées.

**Procédure générale.**
1. Détecter les lacunes ([[SCC-CAP-0035]]).
2. Détecter les contradictions ([[SCC-CAP-0036]]).
3. Agréger en un diagnostic tracé par identifiants.

**Critères de réussite.** Lacunes et contradictions listées et tracées ; diagnostic
exploitable pour l'action.
**Limites.** Contradictions déclarées/structurelles ; pas de détection sémantique en
V1.
**Invocation (BrainAI / Agents).** `auditer_savoir()` → diagnostic ; base des
suggestions d'acquisition/arbitrage de BrainAI.
**Exemples d'utilisation.** Identifier un concept isolé à enrichir et deux décisions
contradictoires à arbitrer.
