# SCC-WF-0002 — Répondre à une question avec citations

| Champ | Valeur |
|-------|--------|
| **Identifiant** | SCC-WF-0002 |
| **Domaine** | A — Cognition & Exploitation |
| **Moteurs SCC concernés** | KNOWLEDGE, REASONING |
| **Acteurs concernés** | BrainAI / Agent / application (humain demandeur) |
| **Déclencheur** | une question métier posée au système |
| **Niveau de maturité** | Établi |
| **Version** | 1.0 |

**Objectif.** Fournir une réponse **ancrée et citée** à une question, à partir de la
connaissance consolidée.

**Description.** Plan de Q&A ancrée (base du RAG de BrainAI) : charger le graphe,
assembler le contexte, répondre avec citations et chaîne de raisonnement.

**Préconditions.** Connaissance consolidée disponible (`knowledge.json` + `graph.json`).
**Postconditions.** Réponses classées, chacune citant ses sources.
**Entrées.** Une question + une limite de résultats.
**Sorties.** Réponses citées + chaînes de raisonnement.

**Skills utilisés.** [[SCC-SKILL-0020]], [[SCC-SKILL-0023]], [[SCC-SKILL-0021]].
**Capacités utilisées.** [[SCC-CAP-0029]], [[SCC-CAP-0033]], [[SCC-CAP-0032]],
[[SCC-CAP-0034]].

**Étapes détaillées.**
1. *(raisonnement)* Charger le graphe de connaissance (lecture seule).
2. Optionnel : cibler par recherche de connaissance ([[SCC-SKILL-0020]]).
3. Assembler le contexte autour du sujet ([[SCC-SKILL-0023]]).
4. Répondre avec citations et chaîne ([[SCC-SKILL-0021]]).
5. Retourner les réponses ordonnées.

**Points de contrôle.** Chaque réponse **doit** porter des citations (connaissance +
provenance) ; sinon la réponse est rejetée.
**Critères de réussite.** Réponses pertinentes, ordonnées, **toutes citées** ;
aucune affirmation sans source.
**Exceptions.** Aucune correspondance → « aucune réponse ancrée » (jamais
d'invention) ; graphe vide → escalade vers [[SCC-WF-0001]].
**Doctrines liées.** [[SCC-DOC-0016]], [[SCC-DOC-0029]], [[SCC-DOC-0007]].
**ADR liés.** Aucun à ce jour.
