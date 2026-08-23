# SCC-SKILL-0032 — Nettoyer avant livraison

| Champ | Valeur |
|-------|--------|
| **Identifiant** | SCC-SKILL-0032 |
| **Famille** | G — Vérifier |
| **Moteur(s) concerné(s)** | Transverse |
| **Niveau de maturité** | Opérationnel |
| **Version** | 1.0 |

**Objectif.** Garantir un livrable propre : aucune pollution runtime ni cache.

**Description.** Méthode de nettoyage : suppression des caches et sorties runtime,
vérification que seuls code/docs/config sont livrés.

**Capacités utilisées.** [[SCC-CAP-0051]], [[SCC-CAP-0053]].
**Doctrines concernées.** [[SCC-DOC-0027]], [[SCC-DOC-0023]], [[SCC-DOC-0022]].
**Prérequis.** Tests exécutés (susceptibles d'avoir généré des artefacts).
**Entrées.** Le dépôt/dossier du livrable.
**Sorties.** Un livrable propre, prêt à versionner.

**Procédure générale.**
1. Supprimer caches (`__pycache__`, `.pytest_cache`) et fichiers système (`.DS_Store`).
2. Vérifier l'absence de sorties runtime (magasins, index, rapports) hors `.gitkeep`.
3. Confirmer « uniquement code/docs/config » et l'absence de secret/donnée réelle.

**Critères de réussite.** Aucun artefact runtime, cache ou secret dans le livrable ;
dossiers runtime conservés par `.gitkeep`.
**Limites.** Nettoyage du périmètre livré (n'affecte pas les exécutions externes).
**Invocation (BrainAI / Agents).** `nettoyer(dépôt)` → livrable propre.
**Exemples d'utilisation.** Préparer un module au commit après avoir lancé ses tests.
