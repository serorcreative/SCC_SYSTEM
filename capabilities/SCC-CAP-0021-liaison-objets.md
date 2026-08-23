# SCC-CAP-0021 — Liaison d'objets

| Champ | Valeur |
|-------|--------|
| **Identifiant** | SCC-CAP-0021 |
| **Catégorie** | C — Mémoire & Persistance |
| **Moteur(s) concerné(s)** | SCC_MEMORY |
| **Niveau de maturité** | Stable (V1) |
| **Statut** | Disponible |
| **Version** | 1.0 |

**Objectif.** Créer des relations typées et dirigées entre objets de mémoire.

**Description.** SCC relie deux objets par une relation (ex. `derived_from`), calcule
les rétro-liens, protège de l'auto-lien et des doublons — ces liens deviennent des
relations de connaissance en aval.

**Entrées.** Deux objets + un type de relation.
**Sorties.** Un lien + les rétro-liens calculables.
**Contrats de données utilisés.** Liens (`Link`) ; cible : [[SCC-CAP-0043]].
**Prérequis.** Objets existants.
**Dépendances.** Aucune.
**Limitations.** Liens créés explicitement (pas d'inférence automatique en mémoire).
**Composants consommateurs.** Connaissance (structuration des relations) ; en cible :
graphe de mémoire.
**Doctrines liées.** [[SCC-DOC-0018]], [[SCC-DOC-0016]].
**ADR liés.** Aucun à ce jour.
**Exemples d'utilisation.** Marquer qu'une décision dérive d'une doctrine.
