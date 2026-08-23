# SCC-SKILL-0003 — Décompresser et ingérer une archive

| Champ | Valeur |
|-------|--------|
| **Identifiant** | SCC-SKILL-0003 |
| **Famille** | A — Ingérer |
| **Moteur(s) concerné(s)** | SCC_INGESTION |
| **Niveau de maturité** | Opérationnel |
| **Version** | 1.0 |

**Objectif.** Ingérer le contenu d'une archive compressée, en toute sûreté.

**Description.** Méthode combinant décompression protégée et ingestion des fichiers
extraits.

**Capacités utilisées.** [[SCC-CAP-0002]], [[SCC-CAP-0004]], puis [[SCC-SKILL-0002]].
**Doctrines concernées.** [[SCC-DOC-0023]], [[SCC-DOC-0016]], [[SCC-DOC-0020]].
**Prérequis.** Archive d'un format supporté (zip/tar/gz…).
**Entrées.** Un fichier archive.
**Sorties.** Objets cognitifs issus des fichiers extraits + rapport.

**Procédure générale.**
1. Contrôler l'intégrité de l'archive ([[SCC-CAP-0002]]).
2. Décompresser dans un espace isolé, anti « zip slip » ([[SCC-CAP-0004]]).
3. Ingérer les fichiers extraits comme un lot ([[SCC-SKILL-0002]]).

**Critères de réussite.** Extraction sûre (aucune sortie hors cible) ; fichiers
extraits ingérés ; index cohérent.
**Limites.** Formats stdlib uniquement ; pas de 7z/rar en V1.
**Invocation (BrainAI / Agents).** `ingérer(source=<archive>, connecteur=<nom>)`
→ objets + rapport.
**Exemples d'utilisation.** Ingérer un export zippé sans risque d'écriture hors du
répertoire de travail.
