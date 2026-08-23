# SCC-CAP-0007 — Normalisation de texte

| Champ | Valeur |
|-------|--------|
| **Identifiant** | SCC-CAP-0007 |
| **Catégorie** | A — Acquisition & Perception |
| **Moteur(s) concerné(s)** | SCC_INGESTION |
| **Niveau de maturité** | Stable (V1) |
| **Statut** | Disponible |
| **Version** | 1.0 |

**Objectif.** Uniformiser le texte extrait pour un traitement stable en aval.

**Description.** SCC normalise l'encodage (NFC), les fins de ligne, les espaces
superflus, les lignes vides multiples et retire un BOM éventuel — produisant un
texte déterministe.

**Entrées.** Un texte brut extrait.
**Sorties.** Un texte normalisé.
**Contrats de données utilisés.** Texte (contenu de `Document`).
**Prérequis.** Contenu extrait ([[SCC-CAP-0006]]).
**Dépendances.** Aucune.
**Limitations.** Normalisation typographique, pas linguistique (pas de lemmatisation).
**Composants consommateurs.** Découpage, classification ; en cible : toute chaîne de
prétraitement.
**Doctrines liées.** [[SCC-DOC-0021]], [[SCC-DOC-0025]].
**ADR liés.** Aucun à ce jour.
**Exemples d'utilisation.** Rendre deux variantes d'un même texte identiques pour
le calcul d'empreinte et la déduplication.
