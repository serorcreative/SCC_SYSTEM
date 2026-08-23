# SCC-CAP-0034 — Chaînes de raisonnement

| Champ | Valeur |
|-------|--------|
| **Identifiant** | SCC-CAP-0034 |
| **Catégorie** | E — Raisonnement & Inférence |
| **Moteur(s) concerné(s)** | SCC_REASONING |
| **Niveau de maturité** | Stable (V1) |
| **Statut** | Disponible |
| **Version** | 1.0 |

**Objectif.** Exposer les étapes justifiant une conclusion, chacune traçable.

**Description.** SCC produit, pour une réponse ou une inférence, une suite d'étapes
référençant des identifiants de connaissance — rendant le raisonnement
**explicable** de bout en bout.

**Entrées.** Une conclusion + son contexte de graphe.
**Sorties.** Une chaîne d'étapes (`ReasoningStep`).
**Contrats de données utilisés.** `ReasoningStep`, `derivation`.
**Prérequis.** Réponse ou inférence produite.
**Dépendances.** [[SCC-CAP-0031]], [[SCC-CAP-0032]].
**Limitations.** Étapes structurelles (nœuds/relations) ; pas de justification en
langage naturel en V1.
**Composants consommateurs.** Applications explicatives ; en cible : explicabilité
BrainAI.
**Doctrines liées.** [[SCC-DOC-0016]], [[SCC-DOC-0029]].
**ADR liés.** Aucun à ce jour.
**Exemples d'utilisation.** Montrer pourquoi une réponse est proposée, étape par
étape, avec ses sources.
