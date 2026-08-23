# SCC-CAP-0019 — Traçabilité de provenance

| Champ | Valeur |
|-------|--------|
| **Identifiant** | SCC-CAP-0019 |
| **Catégorie** | C — Mémoire & Persistance |
| **Moteur(s) concerné(s)** | SCC_MEMORY (et KNOWLEDGE) |
| **Niveau de maturité** | Stable (V1) |
| **Statut** | Disponible |
| **Version** | 1.0 |

**Objectif.** Tracer, pour chaque objet, l'ensemble des sources qui l'ont nourri.

**Description.** Chaque objet porte une provenance append-only : candidat/source
d'origine, URI, empreinte, confiance, date. Reconstituée, elle remonte jusqu'à la
source brute.

**Entrées.** Un objet + une contribution (source amont).
**Sorties.** Une provenance enrichie.
**Contrats de données utilisés.** Provenance (`ProvenanceEntry`).
**Prérequis.** Objet existant.
**Dépendances.** [[SCC-CAP-0016]].
**Limitations.** Provenance au niveau objet ; le lignage global s'obtient par
chaînage inter-modules.
**Composants consommateurs.** Connaissance, raisonnement (citations) ; en cible :
explicabilité BrainAI.
**Doctrines liées.** [[SCC-DOC-0016]], [[SCC-DOC-0006]].
**ADR liés.** Aucun à ce jour.
**Exemples d'utilisation.** Justifier une connaissance en remontant à ses objets
mémoire puis à leurs sources.
