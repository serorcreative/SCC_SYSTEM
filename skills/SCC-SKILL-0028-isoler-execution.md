# SCC-SKILL-0028 — Isoler une exécution

| Champ | Valeur |
|-------|--------|
| **Identifiant** | SCC-SKILL-0028 |
| **Famille** | F — Orchestrer |
| **Moteur(s) concerné(s)** | SCC_ORCHESTRATOR |
| **Niveau de maturité** | Opérationnel |
| **Version** | 1.0 |

**Objectif.** Confiner une exécution dans un répertoire de travail dédié.

**Description.** Méthode d'isolation : chaque exécution écrit ses artefacts dans un
espace propre, sans polluer les dossiers des composants ni les sorties précédentes.

**Capacités utilisées.** [[SCC-CAP-0038]], [[SCC-CAP-0040]].
**Doctrines concernées.** [[SCC-DOC-0027]], [[SCC-DOC-0022]], [[SCC-DOC-0028]].
**Prérequis.** Un espace de travail allouable.
**Entrées.** Un identifiant d'exécution (ou généré).
**Sorties.** Un répertoire de travail contenant tous les artefacts de l'exécution.

**Procédure générale.**
1. Créer un répertoire de travail unique pour l'exécution.
2. Configurer chaque moteur pour y écrire ses sorties.
3. À la fin, tous les artefacts sont regroupés et isolés.

**Critères de réussite.** Aucune écriture hors du répertoire de travail ; aucun
mélange entre exécutions ; moteurs intacts.
**Limites.** Isolation par système de fichiers (pas de conteneurisation) en V1.
**Invocation (BrainAI / Agents).** paramètre `workdir` des Skills d'orchestration.
**Exemples d'utilisation.** Lancer deux tours de cerveau en parallèle sans collision
d'artefacts.
