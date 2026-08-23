# SCC-SKILL-0015 — Interroger la mémoire

| Champ | Valeur |
|-------|--------|
| **Identifiant** | SCC-SKILL-0015 |
| **Famille** | C — Mémoriser |
| **Moteur(s) concerné(s)** | SCC_MEMORY |
| **Niveau de maturité** | Opérationnel |
| **Version** | 1.0 |

**Objectif.** Retrouver des objets de mémoire par critères multiples.

**Description.** Méthode de recherche filtrée (type, statut, tags, texte, confiance),
résultats ordonnés par confiance puis fraîcheur.

**Capacités utilisées.** [[SCC-CAP-0022]].
**Doctrines concernées.** [[SCC-DOC-0029]], [[SCC-DOC-0016]].
**Prérequis.** Mémoire peuplée.
**Entrées.** Des critères de recherche.
**Sorties.** Une liste d'objets ordonnée.

**Procédure générale.**
1. Formuler les critères (type, statut, tags, texte, seuil, limite).
2. Filtrer et trier ([[SCC-CAP-0022]]).
3. Retourner les résultats (avec provenance).

**Critères de réussite.** Résultats pertinents, ordonnés, tracés jusqu'aux sources.
**Limites.** Recherche lexicale/attributaire ; pas de recherche vectorielle en V1.
**Invocation (BrainAI / Agents).** `chercher_mémoire(type?, statut?, tags?, texte?)`.
**Exemples d'utilisation.** Récupérer toutes les décisions validées mentionnant un
terme, pour préparer un contexte.
