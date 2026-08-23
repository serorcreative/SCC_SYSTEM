# SCC-SKILL-0006 — Extraire les éléments cognitifs d'un corpus

| Champ | Valeur |
|-------|--------|
| **Identifiant** | SCC-SKILL-0006 |
| **Famille** | B — Extraire |
| **Moteur(s) concerné(s)** | SCC_EXTRACTION |
| **Niveau de maturité** | Opérationnel |
| **Version** | 1.0 |

**Objectif.** Produire des candidats cognitifs typés à partir d'un index d'ingestion.

**Description.** Méthode complète d'extraction : détection typée, scoring,
déduplication, écriture des candidats.

**Capacités utilisées.** [[SCC-CAP-0012]], [[SCC-CAP-0013]], [[SCC-CAP-0014]].
**Doctrines concernées.** [[SCC-DOC-0002]], [[SCC-DOC-0026]], [[SCC-DOC-0016]].
**Prérequis.** `index.jsonl` produit par l'ingestion.
**Entrées.** Un index d'ingestion (`index.jsonl`).
**Sorties.** `candidates.jsonl` + rapport d'extraction.

**Procédure générale.**
1. Charger les objets cognitifs (contrat d'ingestion).
2. Détecter les éléments typés ([[SCC-CAP-0012]]).
3. Scorer ([[SCC-CAP-0013]]), filtrer par seuil, dédupliquer ([[SCC-CAP-0014]]).
4. Écrire les candidats et le rapport.

**Critères de réussite.** Candidats typés produits, scorés et sans doublon ;
provenance conservée.
**Limites.** Détection lexicale par marqueurs (pas sémantique) en V1.
**Invocation (BrainAI / Agents).** `extraire(index=<index.jsonl>)` → candidats +
rapport.
**Exemples d'utilisation.** Extraire décisions, doctrines et tâches d'un corpus
ingéré.
