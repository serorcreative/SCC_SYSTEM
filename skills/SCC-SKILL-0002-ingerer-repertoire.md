# SCC-SKILL-0002 — Ingérer un répertoire (lot)

| Champ | Valeur |
|-------|--------|
| **Identifiant** | SCC-SKILL-0002 |
| **Famille** | A — Ingérer |
| **Moteur(s) concerné(s)** | SCC_INGESTION |
| **Niveau de maturité** | Opérationnel |
| **Version** | 1.0 |

**Objectif.** Ingérer tous les fichiers d'un répertoire en un lot cohérent.

**Description.** Méthode d'ingestion d'un ensemble de fichiers via un connecteur,
chaque fichier traversant le pipeline universel, avec un index commun.

**Capacités utilisées.** [[SCC-CAP-0001]], puis toute la chaîne de [[SCC-SKILL-0001]].
**Doctrines concernées.** [[SCC-DOC-0016]], [[SCC-DOC-0018]], [[SCC-DOC-0022]].
**Prérequis.** Répertoire accessible ; connecteur explicite (répertoire = pas
d'auto-détection).
**Entrées.** Un répertoire + un connecteur.
**Sorties.** Objets cognitifs cumulés dans `index.jsonl` + rapports.

**Procédure générale.**
1. Choisir le connecteur adapté au type de lot.
2. Découvrir les unités du répertoire ([[SCC-CAP-0001]]).
3. Pour chaque unité, exécuter [[SCC-SKILL-0001]].
4. Consolider l'index et produire un décompte.

**Critères de réussite.** Tous les fichiers compatibles ingérés ; index cohérent ;
rapports par unité disponibles.
**Limites.** Un seul connecteur par lot ; pas de reprise partielle automatique en V1.
**Invocation (BrainAI / Agents).** `ingérer(source=<dossier>, connecteur=<nom>)`
→ N objets + rapport agrégé.
**Exemples d'utilisation.** Ingérer un dossier de notes Markdown d'un projet.
