# SCC-SKILL-0001 — Ingérer une source unique

| Champ | Valeur |
|-------|--------|
| **Identifiant** | SCC-SKILL-0001 |
| **Famille** | A — Ingérer |
| **Moteur(s) concerné(s)** | SCC_INGESTION |
| **Niveau de maturité** | Opérationnel |
| **Version** | 1.0 |

**Objectif.** Transformer un fichier source unique en objet(s) cognitif(s) indexé(s).

**Description.** Méthode de bout en bout d'ingestion d'un seul fichier, du contrôle
d'intégrité à l'archivage, via le pipeline universel.

**Capacités utilisées.** [[SCC-CAP-0001]], [[SCC-CAP-0002]], [[SCC-CAP-0003]],
[[SCC-CAP-0006]], [[SCC-CAP-0007]], [[SCC-CAP-0009]], [[SCC-CAP-0010]], [[SCC-CAP-0011]].
**Doctrines concernées.** [[SCC-DOC-0016]], [[SCC-DOC-0002]], [[SCC-DOC-0022]].
**Prérequis.** Fichier lisible ; connecteur adapté (explicite ou auto-détecté).
**Entrées.** Un chemin de fichier + un connecteur.
**Sorties.** Objet(s) cognitif(s) dans `index.jsonl` + rapport d'ingestion.

**Procédure générale.**
1. Sélectionner le connecteur ([[SCC-CAP-0001]]) et découvrir l'unité.
2. Contrôler l'intégrité et calculer l'empreinte ([[SCC-CAP-0002]]).
3. Copier en RAW ([[SCC-CAP-0003]]), extraire ([[SCC-CAP-0006]]), normaliser
   ([[SCC-CAP-0007]]).
4. Découper ([[SCC-CAP-0009]]), classer ([[SCC-CAP-0010]]), créer l'objet cognitif
   ([[SCC-CAP-0011]]).
5. Indexer, rapporter, archiver.

**Critères de réussite.** Rapport `ok` ; objet(s) présent(s) dans l'index ; empreinte
et provenance renseignées.
**Limites.** Un fichier à la fois ; binaires catalogués sans OCR (V1).
**Invocation (BrainAI / Agents).** `ingérer(source=<fichier>, connecteur=<nom?>)`
→ objets cognitifs + rapport.
**Exemples d'utilisation.** Ingérer une note Markdown ; ingérer un PDF (catalogue).
