# SCC-SKILL-0020 — Interroger la connaissance

| Champ | Valeur |
|-------|--------|
| **Identifiant** | SCC-SKILL-0020 |
| **Famille** | D — Consolider |
| **Moteur(s) concerné(s)** | SCC_KNOWLEDGE |
| **Niveau de maturité** | Opérationnel |
| **Version** | 1.0 |

**Objectif.** Retrouver des connaissances par critères multiples.

**Description.** Méthode de recherche filtrée (domaine, tags, texte, confiance,
relation), résultats ordonnés.

**Capacités utilisées.** [[SCC-CAP-0029]].
**Doctrines concernées.** [[SCC-DOC-0029]], [[SCC-DOC-0016]].
**Prérequis.** Base de connaissance peuplée.
**Entrées.** Des critères de recherche.
**Sorties.** Une liste d'entrées de connaissance ordonnée.

**Procédure générale.**
1. Formuler les critères (domaine, tags, texte, relation, seuil, limite).
2. Filtrer et trier ([[SCC-CAP-0029]]).
3. Retourner les résultats.

**Critères de réussite.** Résultats pertinents, ordonnés, tracés.
**Limites.** Recherche lexicale/attributaire ; pas de recherche vectorielle en V1.
**Invocation (BrainAI / Agents).** `chercher_connaissance(domaine?, tags?, texte?)`.
**Exemples d'utilisation.** Récupérer les doctrines d'architecture liées à un concept
avant de raisonner.
