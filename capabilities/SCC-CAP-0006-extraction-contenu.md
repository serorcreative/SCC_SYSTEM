# SCC-CAP-0006 — Extraction de contenu

| Champ | Valeur |
|-------|--------|
| **Identifiant** | SCC-CAP-0006 |
| **Catégorie** | A — Acquisition & Perception |
| **Moteur(s) concerné(s)** | SCC_INGESTION |
| **Niveau de maturité** | Stable (V1) |
| **Statut** | Disponible |
| **Version** | 1.0 |

**Objectif.** Extraire le contenu exploitable d'un artefact brut, selon son type.

**Description.** SCC sélectionne un extracteur adapté au type de média (texte,
markdown, JSON, e-mail…) et produit un document exploitable ; les médias binaires
donnent un document « de référence » (métadonnées) pour ne rien perdre.

**Entrées.** Un artefact RAW + son type de média.
**Sorties.** Un `Document` (texte + métadonnées).
**Contrats de données utilisés.** `Document`, `MediaType` (interne).
**Prérequis.** Copie RAW disponible ([[SCC-CAP-0003]]).
**Dépendances.** Aucune (extracteurs stdlib).
**Limitations.** Pas d'OCR/transcription en V1 (binaires catalogués, non lus) —
extension prévue via [[SCC-DOC-0029]].
**Composants consommateurs.** Pipeline d'ingestion ; en cible : extracteurs LLM.
**Doctrines liées.** [[SCC-DOC-0026]], [[SCC-DOC-0030]], [[SCC-DOC-0029]].
**ADR liés.** Aucun à ce jour.
**Exemples d'utilisation.** Extraire le texte d'un Markdown ; aplatir un JSON
d'export ; cataloguer une image sans la lire.
