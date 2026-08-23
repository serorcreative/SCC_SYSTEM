# SCC-CAP-0025 — Canonisation

| Champ | Valeur |
|-------|--------|
| **Identifiant** | SCC-CAP-0025 |
| **Catégorie** | D — Connaissance & Sémantique |
| **Moteur(s) concerné(s)** | SCC_KNOWLEDGE |
| **Niveau de maturité** | Stable (V1) |
| **Statut** | Disponible |
| **Version** | 1.0 |

**Objectif.** Fusionner des objets mémoire compatibles en une connaissance canonique
unique.

**Description.** SCC agrège les objets de même domaine et même sujet (clé canonique)
en une entrée unique cumulant provenance, tags, confiance maximale et versions —
avec historique conservé.

**Entrées.** Objets mémoire validés partageant une clé canonique.
**Sorties.** Une entrée de connaissance canonique.
**Contrats de données utilisés.** `canonical_key`, `KnowledgeEntry`.
**Prérequis.** Promotion en cours ([[SCC-CAP-0023]]).
**Dépendances.** [[SCC-CAP-0014]], [[SCC-CAP-0017]], [[SCC-CAP-0019]].
**Limitations.** Clé canonique = domaine + sujet normalisé (titre sinon contenu).
**Composants consommateurs.** Graphe sémantique, raisonnement ; en cible : savoir
non redondant pour BrainAI.
**Doctrines liées.** [[SCC-DOC-0005]], [[SCC-DOC-0006]], [[SCC-DOC-0016]].
**ADR liés.** Aucun à ce jour.
**Exemples d'utilisation.** Réunir plusieurs expressions d'une même doctrine en une
connaissance unique traçant toutes ses sources.
