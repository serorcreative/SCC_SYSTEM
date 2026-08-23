# SCC-CAP-0051 — Vérification d'intégrité

| Champ | Valeur |
|-------|--------|
| **Identifiant** | SCC-CAP-0051 |
| **Catégorie** | H — Assurance & Gouvernance |
| **Moteur(s) concerné(s)** | Transverse (MEMORY, KNOWLEDGE, REASONING) |
| **Niveau de maturité** | Stable (V1) |
| **Statut** | Disponible |
| **Version** | 1.0 |

**Objectif.** Contrôler la cohérence interne d'un magasin ou d'un graphe.

**Description.** SCC vérifie les empreintes (contenu ↔ checksum), la présence de
provenance, la validité des versions et la résolution des relations/liens — et rend
un rapport de vérifications.

**Entrées.** Un magasin de mémoire, une base de connaissance ou un graphe.
**Sorties.** Un rapport d'intégrité (`Report`).
**Contrats de données utilisés.** `Report`/`Check`.
**Prérequis.** Données à vérifier.
**Dépendances.** Empreintes, provenance, relations.
**Limitations.** Contrôles structurels ; pas de vérification sémantique du contenu.
**Composants consommateurs.** Gouvernance qualité, CI ; en cible : garde-fous BrainAI.
**Doctrines liées.** [[SCC-DOC-0016]], [[SCC-DOC-0014]].
**ADR liés.** Aucun à ce jour.
**Exemples d'utilisation.** Détecter une empreinte incohérente ou une relation
pointant vers un objet absent.
