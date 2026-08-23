# SCC-SKILL-0005 — Cataloguer un actif non textuel

| Champ | Valeur |
|-------|--------|
| **Identifiant** | SCC-SKILL-0005 |
| **Famille** | A — Ingérer |
| **Moteur(s) concerné(s)** | SCC_INGESTION |
| **Niveau de maturité** | Opérationnel |
| **Version** | 1.0 |

**Objectif.** Référencer un média binaire (image, audio, vidéo, PDF) sans en lire le
contenu.

**Description.** Méthode produisant un objet cognitif « catalogue » qui pointe vers
l'actif et conserve ses métadonnées — pour ne rien perdre en attendant l'OCR/ASR.

**Capacités utilisées.** [[SCC-CAP-0002]], [[SCC-CAP-0003]], [[SCC-CAP-0006]],
[[SCC-CAP-0011]].
**Doctrines concernées.** [[SCC-DOC-0030]], [[SCC-DOC-0029]], [[SCC-DOC-0016]].
**Prérequis.** Actif binaire lisible.
**Entrées.** Un fichier média.
**Sorties.** Un objet cognitif de référence + copie RAW archivée.

**Procédure générale.**
1. Contrôler l'intégrité et copier en RAW ([[SCC-CAP-0002]], [[SCC-CAP-0003]]).
2. Produire un document « de référence » (métadonnées, sans texte) ([[SCC-CAP-0006]]).
3. Créer l'objet cognitif catalogue pointant vers l'actif ([[SCC-CAP-0011]]).

**Critères de réussite.** Objet catalogue créé, tracé jusqu'à la source ; aucun
contenu inventé.
**Limites.** Pas d'extraction de contenu du média (OCR/ASR) en V1.
**Invocation (BrainAI / Agents).** `cataloguer(source=<média>)` → objet de référence.
**Exemples d'utilisation.** Référencer une image ou un enregistrement pour un
enrichissement ultérieur.
