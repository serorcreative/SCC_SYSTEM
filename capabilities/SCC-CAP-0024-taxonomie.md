# SCC-CAP-0024 — Taxonomie

| Champ | Valeur |
|-------|--------|
| **Identifiant** | SCC-CAP-0024 |
| **Catégorie** | D — Connaissance & Sémantique |
| **Moteur(s) concerné(s)** | SCC_KNOWLEDGE |
| **Niveau de maturité** | Stable (V1) |
| **Statut** | Disponible |
| **Version** | 1.0 |

**Objectif.** Classer chaque connaissance dans un domaine canonique.

**Description.** SCC associe un type d'élément à un domaine de connaissance
(doctrine, décision, workflow, prompt, leçon, projet, concept, référence) selon une
table surchargeable ; tout type inconnu tombe en `reference`.

**Entrées.** Un type d'élément + surcharges de configuration.
**Sorties.** Un domaine de connaissance.
**Contrats de données utilisés.** `KnowledgeDomain`.
**Prérequis.** Aucun.
**Dépendances.** Aucune.
**Limitations.** Correspondance déterministe (pas de classification apprise).
**Composants consommateurs.** Consolidation, recherche par domaine ; en cible :
navigation thématique BrainAI.
**Doctrines liées.** [[SCC-DOC-0026]], [[SCC-DOC-0030]].
**ADR liés.** Aucun à ce jour.
**Exemples d'utilisation.** Ranger une décision dans le domaine « decision » ; un
type inconnu dans « reference » sans perte.
