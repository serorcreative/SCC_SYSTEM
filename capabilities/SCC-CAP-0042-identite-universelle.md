# SCC-CAP-0042 — Identité universelle

| Champ | Valeur |
|-------|--------|
| **Identifiant** | SCC-CAP-0042 |
| **Catégorie** | G — Fondation & Contrats |
| **Moteur(s) concerné(s)** | SCC_FOUNDATION |
| **Niveau de maturité** | Stable (V1) |
| **Statut** | Latente |
| **Version** | 1.0 |

**Objectif.** Attribuer et valider des identifiants uniques et sémantiques.

**Description.** Format `<prefix>_<hex>` où le préfixe dit la nature de l'objet. La
génération passe par une fabrique injectable (aléatoire en production, séquentielle
en test) ; les identifiants sont validables.

**Entrées.** Un préfixe.
**Sorties.** Un identifiant valide, ou une validation.
**Contrats de données utilisés.** `Identifier`.
**Prérequis.** Aucun.
**Dépendances.** Aucune.
**Limitations.** Non encore adoptée par les moteurs (chacun a son `new_id` local ;
RF-003).
**Composants consommateurs.** Cible : tous les composants, BrainAI.
**Doctrines liées.** [[SCC-DOC-0021]], [[SCC-DOC-0012]].
**ADR liés.** Aucun à ce jour.
**Exemples d'utilisation.** Générer `mem_…` déterministe en test ; valider un
identifiant reçu.
