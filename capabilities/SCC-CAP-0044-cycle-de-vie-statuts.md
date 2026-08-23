# SCC-CAP-0044 — Cycle de vie & statuts

| Champ | Valeur |
|-------|--------|
| **Identifiant** | SCC-CAP-0044 |
| **Catégorie** | G — Fondation & Contrats |
| **Moteur(s) concerné(s)** | SCC_FOUNDATION |
| **Niveau de maturité** | Stable (V1) |
| **Statut** | Latente |
| **Version** | 1.0 |

**Objectif.** Offrir un cycle de vie canonique avec transitions validées.

**Description.** La Fondation définit les statuts universels (`draft`, `candidate`,
`active`, `validated`, `consolidated`, `deprecated`, `rejected`, `archived`) et les
transitions autorisées — une transition interdite lève une erreur.

**Entrées.** Un statut courant + un statut cible.
**Sorties.** Le statut cible, ou un refus de transition.
**Contrats de données utilisés.** `Status`.
**Prérequis.** Aucun.
**Dépendances.** Aucune.
**Limitations.** Non encore imposée par les moteurs (MEMORY V1 permissif ; RF-006).
**Composants consommateurs.** Cible : MEMORY, KNOWLEDGE, workflows de validation.
**Doctrines liées.** [[SCC-DOC-0018]], [[SCC-DOC-0012]].
**ADR liés.** Aucun à ce jour.
**Exemples d'utilisation.** Interdire une transition `archived → consolidated` ;
autoriser `candidate → validated`.
