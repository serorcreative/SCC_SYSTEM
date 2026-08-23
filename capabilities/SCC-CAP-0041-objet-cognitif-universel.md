# SCC-CAP-0041 — Objet cognitif universel

| Champ | Valeur |
|-------|--------|
| **Identifiant** | SCC-CAP-0041 |
| **Catégorie** | G — Fondation & Contrats |
| **Moteur(s) concerné(s)** | SCC_FOUNDATION |
| **Niveau de maturité** | Stable (V1) |
| **Statut** | Latente (contrat disponible, non encore adopté par les moteurs) |
| **Version** | 1.0 |

**Objectif.** Offrir une enveloppe cognitive unique, superset des objets métier.

**Description.** `SccObject` réunit identité, nature, contenu, statut, confiance,
version, empreinte, métadonnées, provenance, relations et version de schéma. Le pont
`from_legacy` absorbe les objets des moteurs sans les modifier.

**Entrées.** Un contenu (ou un dict de moteur existant).
**Sorties.** Un `SccObject` sérialisable.
**Contrats de données utilisés.** `SccObject` (`schema_version` estampillée).
**Prérequis.** Aucun.
**Dépendances.** [[SCC-CAP-0042]], [[SCC-CAP-0043]], [[SCC-CAP-0044]].
**Limitations.** Non encore branché aux moteurs (migration future ; RF-007).
**Composants consommateurs.** Cible : tous les moteurs migrés, BrainAI, Agents.
**Doctrines liées.** [[SCC-DOC-0001]], [[SCC-DOC-0012]], [[SCC-DOC-0025]].
**ADR liés.** Aucun à ce jour.
**Exemples d'utilisation.** Échanger n'importe quel objet SCC via une enveloppe
commune ; absorber un objet mémoire par `from_legacy`.
