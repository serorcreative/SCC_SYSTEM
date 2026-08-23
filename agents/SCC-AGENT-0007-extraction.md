# SCC-AGENT-0007 — Extraction

| Champ | Valeur |
|-------|--------|
| **Identifiant** | SCC-AGENT-0007 |
| **Famille** | 2 — Cognition (moteurs) |
| **Niveau d'autonomie** | A3 — Autonome de domaine |
| **Niveau de confiance requis** | T2 |
| **Moteurs SCC concernés** | SCC_EXTRACTION |
| **Version** | 1.0 |

**Mission.** Dériver des éléments cognitifs candidats typés depuis les objets ingérés.

**Responsabilités.** Détection typée par marqueurs, scoring de confiance,
déduplication, production des candidats.

**Périmètre d'action.** Le domaine d'extraction, en lecture de l'index d'ingestion.
**Hors périmètre** : ingestion, mémorisation.

**Permissions.** Lire `index.jsonl` ; écrire `candidates.jsonl` ; configurer les
marqueurs ; exécuter l'extraction.

**Limites.** Détection lexicale en V1 ; ne mémorise pas ; ne juge pas la validité
métier (rôle Mémoire/humain).

**Compétences (Skills).** [[SCC-SKILL-0006]], [[SCC-SKILL-0007]], [[SCC-SKILL-0008]],
[[SCC-SKILL-0009]].
**Capacités (Capabilities).** [[SCC-CAP-0012]], [[SCC-CAP-0013]], [[SCC-CAP-0014]].
**Workflows exécutables.** participe à [[SCC-WF-0001]].
**Doctrines applicables.** [[SCC-DOC-0002]], [[SCC-DOC-0026]], [[SCC-DOC-0029]].
**ADR liés.** Aucun à ce jour.

**Interactions.** Consomme la sortie de l'**Ingestion** ; alimente la **Mémoire**
(contrat `candidates.jsonl`) ; piloté par l'**Orchestrateur**.
**Conditions d'escalade.** Besoin d'extraction sémantique (LLM) → Architecte +
[[SCC-DOC-0029]].
**Exemples d'utilisation.** Extraire décisions/doctrines/tâches d'un corpus ; régler
la détection par marqueurs.
