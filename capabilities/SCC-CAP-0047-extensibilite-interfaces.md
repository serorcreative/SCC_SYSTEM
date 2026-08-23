# SCC-CAP-0047 — Extensibilité & interfaces de migration

| Champ | Valeur |
|-------|--------|
| **Identifiant** | SCC-CAP-0047 |
| **Catégorie** | G — Fondation & Contrats |
| **Moteur(s) concerné(s)** | SCC_FOUNDATION |
| **Niveau de maturité** | Stable (V1) |
| **Statut** | Latente |
| **Version** | 1.0 |

**Objectif.** Étendre les vocabulaires par registre et prouver la conformité par
Protocols.

**Description.** La Fondation offre un `Registry` générique (extension des
vocabulaires sans toucher au cœur) et des `Protocol` (capacités d'objet et rôles de
moteur : `Store`, `Source`, `Engine`…) permettant une adoption par typage structurel.

**Entrées.** Une entrée de vocabulaire / un composant à qualifier.
**Sorties.** Un enregistrement / un verdict de conformité structurelle.
**Contrats de données utilisés.** `Registry`, `interfaces` (Protocols).
**Prérequis.** Aucun.
**Dépendances.** Aucune.
**Limitations.** Non encore exploitée par les moteurs (cibles de migration).
**Composants consommateurs.** Cible : tous les composants en migration, BrainAI.
**Doctrines liées.** [[SCC-DOC-0024]], [[SCC-DOC-0026]], [[SCC-DOC-0011]].
**ADR liés.** Aucun à ce jour.
**Exemples d'utilisation.** Enregistrer un nouveau type de relation ; vérifier qu'un
store est conforme au `Protocol Store` sans héritage.
