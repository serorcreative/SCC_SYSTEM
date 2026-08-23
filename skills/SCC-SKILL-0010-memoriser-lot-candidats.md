# SCC-SKILL-0010 — Mémoriser un lot de candidats

| Champ | Valeur |
|-------|--------|
| **Identifiant** | SCC-SKILL-0010 |
| **Famille** | C — Mémoriser |
| **Moteur(s) concerné(s)** | SCC_MEMORY |
| **Niveau de maturité** | Opérationnel |
| **Version** | 1.0 |

**Objectif.** Persister des candidats en objets de mémoire, en collapsant les doublons.

**Description.** Méthode d'ingestion mémoire : création ou fusion selon la clé de
déduplication, provenance tracée, historisation.

**Capacités utilisées.** [[SCC-CAP-0015]], [[SCC-CAP-0016]], [[SCC-CAP-0019]],
[[SCC-CAP-0018]].
**Doctrines concernées.** [[SCC-DOC-0002]], [[SCC-DOC-0006]], [[SCC-DOC-0016]].
**Prérequis.** `candidates.jsonl` disponible.
**Entrées.** Des candidats d'extraction.
**Sorties.** Magasin de mémoire (`memory.json`) + historique.

**Procédure générale.**
1. Charger les candidats (contrat d'extraction).
2. Pour chaque candidat : créer un objet ou fusionner sur clé existante
   ([[SCC-CAP-0015]], [[SCC-CAP-0016]]).
3. Tracer la provenance ([[SCC-CAP-0019]]) et consigner l'événement ([[SCC-CAP-0018]]).
4. Persister le magasin.

**Critères de réussite.** Objets créés/fusionnés cohérents ; doublons collapsés ;
provenance et historique renseignés.
**Limites.** Fusion sur clé exacte au niveau mémoire.
**Invocation (BrainAI / Agents).** `mémoriser(candidats=<candidates.jsonl>)` →
mémoire mise à jour.
**Exemples d'utilisation.** Mémoriser les décisions extraites d'un projet, deux
sources d'une même décision étant fusionnées.
