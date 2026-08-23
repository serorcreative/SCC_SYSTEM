# SCC-CAP-0013 — Scoring de confiance

| Champ | Valeur |
|-------|--------|
| **Identifiant** | SCC-CAP-0013 |
| **Catégorie** | B — Structuration cognitive |
| **Moteur(s) concerné(s)** | SCC_EXTRACTION |
| **Niveau de maturité** | Stable (V1) |
| **Statut** | Disponible |
| **Version** | 1.0 |

**Objectif.** Attribuer à chaque candidat un score de confiance déterministe.

**Description.** SCC calcule un score dans [0, 1] combinant la densité de marqueurs
et la substance du contenu — un signal de priorisation transparent, pas une vérité.

**Entrées.** Un candidat cognitif.
**Sorties.** Un score de confiance normalisé.
**Contrats de données utilisés.** Champ `confidence` de `CognitiveCandidate`.
**Prérequis.** Candidat extrait.
**Dépendances.** Confiance normalisée ([[SCC-CAP-0046]] en cible Fondation).
**Limitations.** Score heuristique, non appris.
**Composants consommateurs.** Déduplication, filtrage, mémoire ; en cible : scoring
sémantique.
**Doctrines liées.** [[SCC-DOC-0016]], [[SCC-DOC-0021]].
**ADR liés.** Aucun à ce jour.
**Exemples d'utilisation.** Prioriser les candidats les plus fiables ; filtrer sous
un seuil de confiance.
