# SCC-SKILL-0016 — Consolider la mémoire validée en connaissance

| Champ | Valeur |
|-------|--------|
| **Identifiant** | SCC-SKILL-0016 |
| **Famille** | D — Consolider |
| **Moteur(s) concerné(s)** | SCC_KNOWLEDGE |
| **Niveau de maturité** | Opérationnel |
| **Version** | 1.0 |

**Objectif.** Bâtir la base de connaissance à partir de la mémoire validée.

**Description.** Méthode complète de consolidation : filtrage `validated`, taxonomie,
promotion/canonisation, structuration des relations, export du graphe.

**Capacités utilisées.** [[SCC-CAP-0023]], [[SCC-CAP-0024]], [[SCC-CAP-0025]],
[[SCC-CAP-0026]], [[SCC-CAP-0027]].
**Doctrines concernées.** [[SCC-DOC-0002]], [[SCC-DOC-0018]], [[SCC-DOC-0016]].
**Prérequis.** Objets mémoire au statut `validated`.
**Entrées.** Export mémoire (`memory.json`).
**Sorties.** `knowledge.json` + `graph.json` + rapport.

**Procédure générale.**
1. Charger les objets `validated` (contrat mémoire, filtre de statut).
2. Classer par domaine ([[SCC-CAP-0024]]), promouvoir/canoniser ([[SCC-CAP-0023]],
   [[SCC-CAP-0025]]).
3. Structurer les relations ([[SCC-CAP-0026]]) et exporter le graphe ([[SCC-CAP-0027]]).

**Critères de réussite.** Connaissance consolidée, canonique, reliée ; graphe exporté ;
provenance conservée.
**Limites.** Ne consomme que le statut `validated`.
**Invocation (BrainAI / Agents).** `consolider(mémoire=<memory.json>)` → connaissance
+ graphe.
**Exemples d'utilisation.** Construire le savoir d'un projet à partir de sa mémoire
validée.
