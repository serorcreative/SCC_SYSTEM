# SCC-AGENT-0010 — Raisonnement

| Champ | Valeur |
|-------|--------|
| **Identifiant** | SCC-AGENT-0010 |
| **Famille** | 2 — Cognition (moteurs) |
| **Niveau d'autonomie** | A3 — Autonome de domaine |
| **Niveau de confiance requis** | T2 |
| **Moteurs SCC concernés** | SCC_REASONING |
| **Version** | 1.0 |

**Mission.** Inférer, relier, répondre et alerter à partir de la connaissance —
**sans créer de connaissance**.

**Responsabilités.** Traversée de graphe, inférence symbolique, réponses ancrées,
chaînes de raisonnement, détection de lacunes/contradictions, priorisation.

**Périmètre d'action.** Lecture du graphe et production d'inférences/réponses. **Hors
périmètre** : toute écriture dans la connaissance ([[SCC-DOC-0007]]).

**Permissions.** Lire `knowledge.json` + `graph.json` (**lecture seule**) ; écrire
inférences/rapports dans ses propres espaces.

**Limites.** Ne modifie jamais la connaissance ; toute affirmation est **citée**
([[SCC-DOC-0016]]) ; aucun LLM en V1 ([[SCC-DOC-0029]]).

**Compétences (Skills).** [[SCC-SKILL-0021]]…[[SCC-SKILL-0025]].
**Capacités (Capabilities).** [[SCC-CAP-0030]]…[[SCC-CAP-0037]].
**Workflows exécutables.** [[SCC-WF-0002]], [[SCC-WF-0003]] ; participe à [[SCC-WF-0001]].
**Doctrines applicables.** [[SCC-DOC-0007]], [[SCC-DOC-0016]], [[SCC-DOC-0029]].
**ADR liés.** Aucun à ce jour.

**Interactions.** Consomme la **Connaissance** ; fournit réponses/alertes à l'**API**,
au **Superviseur (BrainAI)** et aux applications ; point d'ancrage d'une future règle
LLM de BrainAI.
**Conditions d'escalade.** Contradiction critique détectée → Connaissance +
Architecte ; besoin d'inférence LLM → Architecte ([[SCC-DOC-0029]]).
**Exemples d'utilisation.** Répondre à une question avec citations ; auditer le savoir.
