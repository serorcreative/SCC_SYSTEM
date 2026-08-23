# SCC-SKILL-0034 — Vérifier la compatibilité de schéma

| Champ | Valeur |
|-------|--------|
| **Identifiant** | SCC-SKILL-0034 |
| **Famille** | H — Fonder & Migrer |
| **Moteur(s) concerné(s)** | SCC_FOUNDATION (cible : tous) |
| **Niveau de maturité** | Préparé |
| **Version** | 1.0 |

**Objectif.** Garantir qu'un document échangé est compatible avec le consommateur.

**Description.** Méthode de négociation : lire la `schema_version` d'un document et
vérifier la compatibilité (même majeur, mineur fourni ≥ requis) à la frontière.

**Capacités utilisées.** [[SCC-CAP-0046]].
**Doctrines concernées.** [[SCC-DOC-0017]], [[SCC-DOC-0010]], [[SCC-DOC-0025]].
**Prérequis.** Document estampillé `schema_version`.
**Entrées.** La version fournie + la version requise.
**Sorties.** Un verdict de compatibilité (ou une erreur explicite).

**Procédure générale.**
1. Lire la `schema_version` du document.
2. Comparer à la version requise du consommateur ([[SCC-CAP-0046]]).
3. Accepter, ou refuser avec une erreur de compatibilité claire.

**Critères de réussite.** Incompatibilité détectée **avant** traitement ; verdict
explicite.
**Limites.** `Préparé` : estampillage à généraliser dans les moteurs.
**Invocation (BrainAI / Agents).** `compatible?(fourni, requis)` — garde d'entrée
d'un consommateur.
**Exemples d'utilisation.** Refuser des données de schéma majeur différent avant de
les consommer.
