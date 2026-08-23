# SCC-CAP-0045 — Primitives déterministes (empreintes, confiance, temps)

| Champ | Valeur |
|-------|--------|
| **Identifiant** | SCC-CAP-0045 |
| **Catégorie** | G — Fondation & Contrats |
| **Moteur(s) concerné(s)** | SCC_FOUNDATION |
| **Niveau de maturité** | Stable (V1) |
| **Statut** | Latente |
| **Version** | 1.0 |

**Objectif.** Fournir les primitives partagées : empreintes, confiance, temps.

**Description.** La Fondation offre la normalisation de texte, l'empreinte SHA-256 et
la clé canonique ; la confiance bornée [0, 1] (chaîne = produit, agrégation = max) ;
et une horloge injectable UTC ISO-8601 — socle du déterminisme.

**Entrées.** Texte, scores, ou demande d'horodatage.
**Sorties.** Empreintes/clés, confiance normalisée, horodatages.
**Contrats de données utilisés.** `hashing`, `confidence`, `timeutil`.
**Prérequis.** Aucun.
**Dépendances.** Aucune.
**Limitations.** Non encore adoptée par les moteurs (RF-002, RF-004 : SHA-1 → SHA-256).
**Composants consommateurs.** Cible : tous les composants.
**Doctrines liées.** [[SCC-DOC-0021]], [[SCC-DOC-0012]], [[SCC-DOC-0020]].
**ADR liés.** Aucun à ce jour.
**Exemples d'utilisation.** Calculer une empreinte reproductible ; combiner des
confiances le long d'une chaîne d'inférence.
