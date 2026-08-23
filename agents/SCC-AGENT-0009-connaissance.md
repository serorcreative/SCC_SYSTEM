# SCC-AGENT-0009 — Connaissance

| Champ | Valeur |
|-------|--------|
| **Identifiant** | SCC-AGENT-0009 |
| **Famille** | 2 — Cognition (moteurs) |
| **Niveau d'autonomie** | A3 — Autonome de domaine |
| **Niveau de confiance requis** | T2 |
| **Moteurs SCC concernés** | SCC_KNOWLEDGE |
| **Version** | 1.0 |

**Mission.** Consolider la mémoire validée en connaissance canonique et organisée.

**Responsabilités.** Promotion, taxonomie, canonisation, structuration des relations,
vue sémantique, contrôle de cohérence, recherche.

**Périmètre d'action.** La base de connaissance et le graphe. **Hors périmètre** :
inférence/raisonnement (rôle Raisonnement) ; validation (rôle Mémoire).

**Permissions.** Lire les objets `validated` ; écrire `knowledge.json` + `graph.json`
+ historique ; rechercher ; contrôler la cohérence.

**Limites.** Ne consomme que le statut `validated` ; ne crée pas de connaissance par
inférence (rôle Raisonnement, lecture seule).

**Compétences (Skills).** [[SCC-SKILL-0016]]…[[SCC-SKILL-0020]].
**Capacités (Capabilities).** [[SCC-CAP-0023]]…[[SCC-CAP-0029]].
**Workflows exécutables.** participe à [[SCC-WF-0001]] ; sert [[SCC-WF-0002]],
[[SCC-WF-0003]].
**Doctrines applicables.** [[SCC-DOC-0002]], [[SCC-DOC-0016]], [[SCC-DOC-0018]].
**ADR liés.** Aucun à ce jour.

**Interactions.** Consomme la **Mémoire** ; alimente le **Raisonnement** (contrats
`knowledge.json` + `graph.json`) ; signale conflits/doublons.
**Conditions d'escalade.** Conflit de connaissance non trivial → Raisonnement (audit)
puis Architecte.
**Exemples d'utilisation.** Consolider un savoir de projet ; exporter le graphe ;
contrôler la cohérence.
