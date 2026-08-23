# SCC-CAP-0048 — Événements & jobs (audit & travail)

| Champ | Valeur |
|-------|--------|
| **Identifiant** | SCC-CAP-0048 |
| **Catégorie** | G — Fondation & Contrats |
| **Moteur(s) concerné(s)** | SCC_FOUNDATION |
| **Niveau de maturité** | Stable (V1) |
| **Statut** | Latente |
| **Version** | 1.0 |

**Objectif.** Fournir les contrats d'événement d'audit et d'unité de travail.

**Description.** La Fondation définit `Event` (fait horodaté immuable, base d'un
journal d'audit) et `Job` (traitement à réaliser, avec cycle de vie `pending →
running → succeeded|failed|cancelled`). Ces contrats préparent l'automatisation.

**Entrées.** Un fait à consigner / un traitement à ordonnancer.
**Sorties.** Un `Event` / un `Job` sérialisables.
**Contrats de données utilisés.** `Event`, `Job`.
**Prérequis.** Aucun.
**Dépendances.** [[SCC-CAP-0042]], [[SCC-CAP-0045]].
**Limitations.** Contrats **latents** : aucun moteur ne les consomme aujourd'hui ;
prévus pour watchers/orchestration/files (RF-008).
**Composants consommateurs.** Cible : automatisation, orchestration, Agents.
**Doctrines liées.** [[SCC-DOC-0006]], [[SCC-DOC-0016]], [[SCC-DOC-0004]].
**ADR liés.** Aucun à ce jour.
**Exemples d'utilisation.** Journaliser une transition en `Event` ; représenter une
tâche d'ingestion planifiée en `Job`.
