# SCC-CAP-0016 — Fusion cognitive

| Champ | Valeur |
|-------|--------|
| **Identifiant** | SCC-CAP-0016 |
| **Catégorie** | C — Mémoire & Persistance |
| **Moteur(s) concerné(s)** | SCC_MEMORY |
| **Niveau de maturité** | Stable (V1) |
| **Statut** | Disponible |
| **Version** | 1.0 |

**Objectif.** Fusionner un candidat dans un objet de mémoire existant compatible.

**Description.** Sur un doublon (même clé de déduplication), SCC enrichit la
provenance, unit les tags, retient la confiance maximale et applique une politique
de contenu — les doublons sont ainsi collapsés, jamais dupliqués.

**Entrées.** Un candidat + un objet de mémoire existant.
**Sorties.** L'objet enrichi (provenance+, tags∪, confiance=max).
**Contrats de données utilisés.** `MemoryObject`, `dedup_key`.
**Prérequis.** Objet cible identifié par clé.
**Dépendances.** [[SCC-CAP-0014]], [[SCC-CAP-0019]].
**Limitations.** Fusion sur clé exacte au niveau mémoire (proximité gérée en amont).
**Composants consommateurs.** Mémoire ; en cible : consolidation de connaissances.
**Doctrines liées.** [[SCC-DOC-0005]], [[SCC-DOC-0006]].
**ADR liés.** Aucun à ce jour.
**Exemples d'utilisation.** Consolider deux sources d'une même décision en un objet
unique traçant les deux origines.
