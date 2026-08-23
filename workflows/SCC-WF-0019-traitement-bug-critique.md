# SCC-WF-0019 — Traitement d'un bug critique

| Champ | Valeur |
|-------|--------|
| **Identifiant** | SCC-WF-0019 |
| **Domaine** | D — Qualité & Release |
| **Moteurs SCC concernés** | le composant affecté (potentiellement gelé) |
| **Acteurs concernés** | architecte principal (humain) + assistant IA |
| **Déclencheur** | un défaut critique constaté sur un composant stable |
| **Niveau de maturité** | Défini |
| **Version** | 1.0 |

**Objectif.** Corriger un bug critique sur un composant gelé, avec le minimum de
changement.

**Description.** Plan de correctif : reproduire, corriger au plus juste, tester la
non-régression, publier un correctif de version.

**Préconditions.** Bug **critique** confirmé (le gel n'autorise que ce cas et les
migrations dédiées).
**Postconditions.** Correctif publié (`X.Y.Z+1`) ; non-régression garantie.
**Entrées.** Un rapport de bug critique reproductible.
**Sorties.** Version de correctif + test de non-régression + changelog.

**Skills utilisés.** [[SCC-SKILL-0029]], [[SCC-SKILL-0031]], [[SCC-SKILL-0032]],
[[SCC-SKILL-0038]].
**Capacités utilisées.** [[SCC-CAP-0051]], [[SCC-CAP-0052]], [[SCC-CAP-0053]].

**Étapes détaillées.**
1. Reproduire le bug par un **test qui échoue** (preuve).
2. Corriger au plus juste, sans élargir le périmètre (pas de « tant que j'y suis »).
3. Le test passe ; vérifier la **non-régression** (toute la suite verte).
4. Documenter, incrémenter le **correctif**, publier après **validation humaine**.

**Points de contrôle.** Le gel n'est levé que pour le correctif ; aucun changement
hors périmètre ; non-régression prouvée ; **push validé par un humain**.
**Critères de réussite.** Bug corrigé, test de non-régression ajouté, correctif
publié ; aucun effet de bord.
**Exceptions.** Bug non critique → **ne pas** modifier le composant gelé ; consigner
dans `FUTURE_REFACTORING.md` ([[SCC-DOC-0028]]).
**Doctrines liées.** [[SCC-DOC-0028]], [[SCC-DOC-0014]], [[SCC-DOC-0030]].
**ADR liés.** Aucun sauf si la correction touche un contrat.
