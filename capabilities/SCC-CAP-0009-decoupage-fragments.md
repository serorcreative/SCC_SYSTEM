# SCC-CAP-0009 — Découpage en fragments

| Champ | Valeur |
|-------|--------|
| **Identifiant** | SCC-CAP-0009 |
| **Catégorie** | B — Structuration cognitive |
| **Moteur(s) concerné(s)** | SCC_INGESTION |
| **Niveau de maturité** | Stable (V1) |
| **Statut** | Disponible |
| **Version** | 1.0 |

**Objectif.** Découper un texte normalisé en fragments exploitables (chunks).

**Description.** SCC segmente le texte en tranches de taille paramétrable avec
recouvrement, adaptées à l'indexation et au raisonnement ultérieurs.

**Entrées.** Un texte normalisé + paramètres (taille max, recouvrement).
**Sorties.** Une liste ordonnée de fragments (`Chunk`).
**Contrats de données utilisés.** `Chunk` (interne).
**Prérequis.** Texte normalisé ([[SCC-CAP-0007]]).
**Dépendances.** Aucune.
**Limitations.** Découpage par taille de caractères, pas sémantique (pas de coupe
sur frontière de sens) en V1.
**Composants consommateurs.** Création d'objets cognitifs ; en cible : indexation
vectorielle, RAG.
**Doctrines liées.** [[SCC-DOC-0026]].
**ADR liés.** Aucun à ce jour.
**Exemples d'utilisation.** Préparer des fragments pour un futur index d'embeddings.
