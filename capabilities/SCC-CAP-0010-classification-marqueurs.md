# SCC-CAP-0010 — Classification par marqueurs

| Champ | Valeur |
|-------|--------|
| **Identifiant** | SCC-CAP-0010 |
| **Catégorie** | B — Structuration cognitive |
| **Moteur(s) concerné(s)** | SCC_INGESTION |
| **Niveau de maturité** | Stable (V1) |
| **Statut** | Disponible |
| **Version** | 1.0 |

**Objectif.** Attribuer catégorie et tags à un contenu de façon déterministe.

**Description.** SCC classe un contenu à partir de la source, du type de média et de
règles de mots-clés configurables — sans code propre à une source.

**Entrées.** Un contenu + règles de classification (config).
**Sorties.** Une catégorie + des tags.
**Contrats de données utilisés.** `Classification` (interne).
**Prérequis.** Contenu normalisé.
**Dépendances.** Aucune.
**Limitations.** Classification lexicale, pas apprise (pas de modèle) en V1.
**Composants consommateurs.** Création d'objets cognitifs ; en cible : classifieur LLM.
**Doctrines liées.** [[SCC-DOC-0026]], [[SCC-DOC-0029]].
**ADR liés.** Aucun à ce jour.
**Exemples d'utilisation.** Étiqueter « facturation » un document contenant des
mots-clés définis en configuration.
