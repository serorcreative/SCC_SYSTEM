# SCC-SKILL-0022 — Inférer de nouveaux faits

| Champ | Valeur |
|-------|--------|
| **Identifiant** | SCC-SKILL-0022 |
| **Famille** | E — Raisonner |
| **Moteur(s) concerné(s)** | SCC_REASONING |
| **Niveau de maturité** | Opérationnel |
| **Version** | 1.0 |

**Objectif.** Déduire des faits implicites par des règles explicites, tracés.

**Description.** Méthode d'inférence symbolique : application des règles (clôture
transitive, obsolescence…) sur le graphe, avec chemin de dérivation et preuves.

**Capacités utilisées.** [[SCC-CAP-0031]], [[SCC-CAP-0030]].
**Doctrines concernées.** [[SCC-DOC-0029]], [[SCC-DOC-0016]], [[SCC-DOC-0021]].
**Prérequis.** Graphe chargé ; règles configurées.
**Entrées.** Le graphe + un ensemble de règles + un seuil de confiance.
**Sorties.** Des inférences tracées (`inferences.jsonl`).

**Procédure générale.**
1. Charger le graphe et sélectionner les règles.
2. Appliquer chaque règle, produire les inférences ([[SCC-CAP-0031]]).
3. Filtrer par confiance, dédupliquer, écrire avec dérivation + preuves.

**Critères de réussite.** Inférences déterministes, chacune tracée (dérivation +
evidence) ; aucune conclusion sans justification.
**Limites.** Symbolique et déterministe ; **aucun LLM** en V1 (extension via règle
LLM, [[SCC-CAP-0031]]).
**Invocation (BrainAI / Agents).** `inférer(règles?)` → inférences tracées. Point
d'entrée d'une future règle LLM de BrainAI.
**Exemples d'utilisation.** Inférer `A part_of C` depuis `A part_of B` et `B part_of C`.
