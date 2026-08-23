# SCC-CAP-0046 — Sérialisation & compatibilité de schéma

| Champ | Valeur |
|-------|--------|
| **Identifiant** | SCC-CAP-0046 |
| **Catégorie** | G — Fondation & Contrats |
| **Moteur(s) concerné(s)** | SCC_FOUNDATION |
| **Niveau de maturité** | Stable (V1) |
| **Statut** | Latente |
| **Version** | 1.0 |

**Objectif.** Sérialiser en JSON canonique et négocier la compatibilité des schémas.

**Description.** La Fondation offre une sérialisation JSON (lisible et canonique
déterministe) et un mécanisme de compatibilité `MAJEUR.MINEUR` : même majeur, mineur
fourni ≥ mineur requis, vérifié à la frontière.

**Entrées.** Une valeur / une version de schéma.
**Sorties.** Un JSON, ou un verdict de compatibilité.
**Contrats de données utilisés.** `serialization`, `SchemaVersion`.
**Prérequis.** Aucun.
**Dépendances.** Aucune.
**Limitations.** Non encore adoptée par les moteurs (estampillage `schema_version` à
généraliser).
**Composants consommateurs.** Cible : tous les producteurs/consommateurs de contrats.
**Doctrines liées.** [[SCC-DOC-0017]], [[SCC-DOC-0010]], [[SCC-DOC-0025]].
**ADR liés.** Aucun à ce jour.
**Exemples d'utilisation.** Refuser des données de schéma incompatible ; produire un
JSON canonique pour empreinte reproductible.
