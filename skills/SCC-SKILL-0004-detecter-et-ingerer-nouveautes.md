# SCC-SKILL-0004 — Détecter et ingérer les nouveautés

| Champ | Valeur |
|-------|--------|
| **Identifiant** | SCC-SKILL-0004 |
| **Famille** | A — Ingérer |
| **Moteur(s) concerné(s)** | SCC_INGESTION |
| **Niveau de maturité** | Préparé |
| **Version** | 1.0 |

**Objectif.** Détecter les fichiers nouveaux/modifiés d'une zone source et les ingérer.

**Description.** Méthode combinant la détection ponctuelle (watcher) et l'ingestion
du delta — infrastructure de la future automatisation.

**Capacités utilisées.** [[SCC-CAP-0008]], puis [[SCC-SKILL-0001]] par nouveauté.
**Doctrines concernées.** [[SCC-DOC-0026]], [[SCC-DOC-0004]], [[SCC-DOC-0016]].
**Prérequis.** Zone source surveillée + instantané d'état.
**Entrées.** Une racine à surveiller.
**Sorties.** Objets cognitifs des seules nouveautés + état mis à jour.

**Procédure générale.**
1. Comparer l'état courant à l'instantané ([[SCC-CAP-0008]]).
2. Pour chaque fichier créé/modifié, exécuter [[SCC-SKILL-0001]].
3. Mémoriser le nouvel état.

**Critères de réussite.** Seules les nouveautés sont ingérées ; l'état est à jour ;
aucune re-ingestion des fichiers inchangés.
**Limites.** Détection **ponctuelle** (déclenchée) en V1 ; pas de boucle continue.
**Invocation (BrainAI / Agents).** `surveiller_et_ingérer(racine=<dir>)` — à
appeler périodiquement par un planificateur/Agent.
**Exemples d'utilisation.** Ingérer automatiquement un nouvel export déposé dans une
zone RAW.
