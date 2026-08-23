# SCC-SKILL-0038 — Livrer un nouveau module

| Champ | Valeur |
|-------|--------|
| **Identifiant** | SCC-SKILL-0038 |
| **Famille** | I — Gouverner & Livrer |
| **Moteur(s) concerné(s)** | Transverse (gouvernance) |
| **Niveau de maturité** | Opérationnel |
| **Version** | 1.0 |

**Objectif.** Construire et livrer un nouveau composant conforme au standard SCC.

**Description.** Méthode de bout en bout : conception, structure canonique, tests,
documentation, nettoyage, revue, dépôt Git privé et push.

**Capacités utilisées.** [[SCC-CAP-0053]], [[SCC-CAP-0051]], [[SCC-CAP-0052]].
**Doctrines concernées.** [[SCC-DOC-0004]], [[SCC-DOC-0008]], [[SCC-DOC-0013]],
[[SCC-DOC-0014]], [[SCC-DOC-0015]].
**Prérequis.** Périmètre figé (rôle, entrées, sorties, contrats).
**Entrées.** Un périmètre de module validé.
**Sorties.** Un dépôt privé `SCC_<NOM>` livré, testé, documenté, poussé + rapport final.

**Procédure générale.**
1. Concevoir avant d'implémenter ([[SCC-DOC-0004]]) ; suivre `SCC_MODULE_TEMPLATE.md`.
2. Construire (src-layout, façade, CLI), tester (unitaire+intégration+CLI, verts).
3. Documenter (`README` + `docs/`).
4. Nettoyer ([[SCC-SKILL-0032]]), passer la revue ([[SCC-SKILL-0031]]).
5. `git init` → commit conventionnel → `gh repo create --private` → push ; vérifier
   l'état distant.
6. Présenter le rapport final.

**Critères de réussite.** Tous les items de `SCC_MODULE_TEMPLATE.md` §9 satisfaits ;
dépôt privé poussé ; aucun moteur gelé modifié.
**Limites.** Suppose un environnement Git/GitHub disponible (autorisations).
**Invocation (BrainAI / Agents).** procédure de chantier (assistant + validation
humaine du push).
**Exemples d'utilisation.** Livrer un futur module `08_API`.
