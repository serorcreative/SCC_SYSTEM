# SCC-CAP-0014 — Déduplication

| Champ | Valeur |
|-------|--------|
| **Identifiant** | SCC-CAP-0014 |
| **Catégorie** | B — Structuration cognitive |
| **Moteur(s) concerné(s)** | SCC_EXTRACTION (et MEMORY, KNOWLEDGE au niveau de leurs clés) |
| **Niveau de maturité** | Stable (V1) |
| **Statut** | Disponible |
| **Version** | 1.0 |

**Objectif.** Éliminer les doublons exacts et proches, en conservant le meilleur.

**Description.** SCC déduplique par clé exacte (type + contenu normalisé) et par
similarité de Jaccard, en gardant le représentant de plus forte confiance.

**Entrées.** Une liste de candidats.
**Sorties.** Une liste dédupliquée + un décompte de doublons retirés.
**Contrats de données utilisés.** `dedup_key` ; `CognitiveCandidate`.
**Prérequis.** Candidats scorés.
**Dépendances.** [[SCC-CAP-0013]], normalisation/empreintes.
**Limitations.** Similarité lexicale (Jaccard), pas sémantique (paraphrase profonde
non détectée) en V1.
**Composants consommateurs.** Mémoire (fusion), connaissance (canonisation) ; en
cible : déduplication par embeddings.
**Doctrines liées.** [[SCC-DOC-0005]], [[SCC-DOC-0016]].
**ADR liés.** Aucun à ce jour.
**Exemples d'utilisation.** Fusionner deux formulations quasi identiques d'une même
décision.
