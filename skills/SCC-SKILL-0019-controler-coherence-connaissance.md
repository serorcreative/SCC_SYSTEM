# SCC-SKILL-0019 — Contrôler la cohérence de la connaissance

| Champ | Valeur |
|-------|--------|
| **Identifiant** | SCC-SKILL-0019 |
| **Famille** | D — Consolider |
| **Moteur(s) concerné(s)** | SCC_KNOWLEDGE |
| **Niveau de maturité** | Opérationnel |
| **Version** | 1.0 |

**Objectif.** Repérer doublons canoniques et conflits potentiels dans la connaissance.

**Description.** Méthode d'analyse de cohérence : détection des entrées de même clé
canonique (anomalie) et des paires normatives au sujet proche mais au contenu
divergent.

**Capacités utilisées.** [[SCC-CAP-0028]].
**Doctrines concernées.** [[SCC-DOC-0016]], [[SCC-DOC-0014]].
**Prérequis.** Connaissance consolidée.
**Entrées.** La base de connaissance.
**Sorties.** Un rapport de cohérence (doublons, conflits).

**Procédure générale.**
1. Grouper par clé canonique ; signaler les groupes multiples ([[SCC-CAP-0028]]).
2. Comparer les entrées normatives (doctrine/décision) par similarité de sujet.
3. Signaler les paires au contenu divergent ; produire le rapport.

**Critères de réussite.** Doublons et conflits potentiels listés, tracés par
identifiants.
**Limites.** Détection lexicale (similarité de titre) en V1.
**Invocation (BrainAI / Agents).** `analyser_cohérence()` → rapport.
**Exemples d'utilisation.** Signaler deux doctrines contradictoires sur un même sujet.
