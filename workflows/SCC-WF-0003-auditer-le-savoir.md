# SCC-WF-0003 — Auditer le savoir

| Champ | Valeur |
|-------|--------|
| **Identifiant** | SCC-WF-0003 |
| **Domaine** | A — Cognition & Exploitation |
| **Moteurs SCC concernés** | KNOWLEDGE, REASONING |
| **Acteurs concernés** | BrainAI / Agent / architecte (humain) |
| **Déclencheur** | besoin de diagnostiquer l'état du savoir |
| **Niveau de maturité** | Établi |
| **Version** | 1.0 |

**Objectif.** Diagnostiquer lacunes et contradictions du savoir, et prioriser.

**Description.** Plan d'audit : contrôle de cohérence côté connaissance, détection de
lacunes/contradictions côté raisonnement, priorisation, rapport.

**Préconditions.** Connaissance consolidée + graphe disponibles.
**Postconditions.** Diagnostic tracé (lacunes, contradictions, priorités) écrit.
**Entrées.** La base de connaissance + le graphe.
**Sorties.** Un rapport d'audit du savoir.

**Skills utilisés.** [[SCC-SKILL-0019]], [[SCC-SKILL-0024]], [[SCC-SKILL-0025]],
[[SCC-SKILL-0030]].
**Capacités utilisées.** [[SCC-CAP-0028]], [[SCC-CAP-0035]], [[SCC-CAP-0036]],
[[SCC-CAP-0037]].

**Étapes détaillées.**
1. *(connaissance)* Contrôler la cohérence (doublons/conflits) ([[SCC-SKILL-0019]]).
2. *(raisonnement)* Détecter lacunes et contradictions ([[SCC-SKILL-0024]]).
3. Prioriser les connaissances ([[SCC-SKILL-0025]]).
4. Agréger en un rapport tracé ([[SCC-SKILL-0030]]).

**Points de contrôle.** Chaque anomalie tracée par identifiants ; aucune coupe
silencieuse.
**Critères de réussite.** Diagnostic complet et exploitable (lacunes,
contradictions, priorités) ; tout tracé jusqu'aux sources.
**Exceptions.** Aucune anomalie → rapport « sain » ; base vide → escalade vers
[[SCC-WF-0001]].
**Doctrines liées.** [[SCC-DOC-0016]], [[SCC-DOC-0030]], [[SCC-DOC-0014]].
**ADR liés.** Aucun à ce jour.
