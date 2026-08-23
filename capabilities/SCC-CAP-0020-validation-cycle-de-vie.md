# SCC-CAP-0020 — Validation (cycle de vie)

| Champ | Valeur |
|-------|--------|
| **Identifiant** | SCC-CAP-0020 |
| **Catégorie** | C — Mémoire & Persistance |
| **Moteur(s) concerné(s)** | SCC_MEMORY |
| **Niveau de maturité** | Stable (V1) |
| **Statut** | Disponible |
| **Version** | 1.0 |

**Objectif.** Faire évoluer le statut d'un objet dans son cycle de vie.

**Description.** SCC gère les transitions candidat → validé / rejeté / archivé,
consignées dans l'historique. Le statut « validé » conditionne la promotion en
connaissance.

**Entrées.** Un objet + un statut cible.
**Sorties.** L'objet au nouveau statut + un événement d'historique.
**Contrats de données utilisés.** Statut (`status`) ; cible Fondation : [[SCC-CAP-0044]].
**Prérequis.** Objet existant.
**Dépendances.** [[SCC-CAP-0018]].
**Limitations.** MEMORY V1 n'impose pas encore les transitions validées de la
Fondation (voir `FUTURE_REFACTORING.md` RF-006).
**Composants consommateurs.** Connaissance (filtre `validated`) ; en cible :
validation humaine ou par Agent.
**Doctrines liées.** [[SCC-DOC-0018]], [[SCC-DOC-0016]].
**ADR liés.** Aucun à ce jour.
**Exemples d'utilisation.** Valider une décision pour qu'elle soit consolidée en
connaissance.
