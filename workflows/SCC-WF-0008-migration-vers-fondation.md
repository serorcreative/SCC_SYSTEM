# SCC-WF-0008 — Migration progressive vers la Fondation

| Champ | Valeur |
|-------|--------|
| **Identifiant** | SCC-WF-0008 |
| **Domaine** | B — Construction & Livraison |
| **Moteurs SCC concernés** | un moteur, vers SCC_FOUNDATION |
| **Acteurs concernés** | architecte (humain) + assistant IA |
| **Déclencheur** | chantier de migration décidé pour un moteur |
| **Niveau de maturité** | Planifié |
| **Version** | 1.0 |

**Objectif.** Faire adopter la Fondation par un moteur, par petits pas rétrocompatibles.

**Description.** Plan de migration douce : primitives partagées d'abord, puis
objets-valeur, enfin l'objet pivot — chaque pas testé et versionné.

**Préconditions.** Chantier dédié ouvert ; tests du moteur verts avant migration ;
impacts identifiés (`FUTURE_REFACTORING.md`).
**Postconditions.** Le moteur utilise la Fondation ; tests verts ; aucune régression.
**Entrées.** Le moteur à migrer + le périmètre de migration.
**Sorties.** Moteur migré (partiellement), livré et versionné.

**Skills utilisés.** [[SCC-SKILL-0035]], [[SCC-SKILL-0037]], [[SCC-SKILL-0033]],
[[SCC-SKILL-0034]], [[SCC-SKILL-0031]].
**Capacités utilisées.** [[SCC-CAP-0045]], [[SCC-CAP-0047]], [[SCC-CAP-0041]],
[[SCC-CAP-0046]].

**Étapes détaillées.**
1. *(humain)* Ouvrir le chantier ; le moteur cesse d'être gelé pour ce périmètre.
2. Migrer les **primitives** partagées (rapport, temps, id, empreintes) —
   drop-in ([[SCC-SKILL-0035]]).
3. Adopter les **objets-valeur** (provenance, relations, statuts).
4. Exposer les **interfaces** (Protocols) et, à terme, produire des `SccObject`
   ([[SCC-SKILL-0037]], [[SCC-SKILL-0033]]).
5. Estampiller `schema_version` et vérifier la compatibilité ([[SCC-SKILL-0034]]).
6. Tester, planifier la **réindexation** si empreintes changées ; livrer.

**Points de contrôle.** Chaque pas rétrocompatible et testé ; réindexation planifiée
avant tout changement d'empreinte (SHA-1 → SHA-256) ; aucune régression.
**Critères de réussite.** Fondation adoptée sur le périmètre ; tests verts ;
comportement inchangé ou documenté.
**Exceptions.** Régression détectée → rollback du pas ; rupture inévitable →
[[SCC-WF-0018]] + ADR.
**Doctrines liées.** [[SCC-DOC-0011]], [[SCC-DOC-0012]], [[SCC-DOC-0028]], [[SCC-DOC-0001]].
**ADR liés.** Recommandé (impact empreintes/compatibilité).
