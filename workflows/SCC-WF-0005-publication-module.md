# SCC-WF-0005 — Publication d'un module

| Champ | Valeur |
|-------|--------|
| **Identifiant** | SCC-WF-0005 |
| **Domaine** | B — Construction & Livraison |
| **Moteurs SCC concernés** | le composant à publier |
| **Acteurs concernés** | architecte (humain, validation) + assistant IA |
| **Déclencheur** | un composant revu et prêt à livrer |
| **Niveau de maturité** | Établi |
| **Version** | 1.0 |

**Objectif.** Versionner et publier un composant en dépôt privé, proprement.

**Description.** Plan de publication : nettoyage, init Git, commit conventionnel,
création du dépôt GitHub privé, push, vérification.

**Préconditions.** Composant testé (verts), documenté, revu ([[SCC-WF-0016]]).
**Postconditions.** Dépôt privé `SCC_<NOM>` sur `serorcreative`, branche `main`,
à jour.
**Entrées.** Un composant prêt à livrer.
**Sorties.** Un dépôt privé poussé + confirmation d'état distant.

**Skills utilisés.** [[SCC-SKILL-0032]], [[SCC-SKILL-0038]].
**Capacités utilisées.** [[SCC-CAP-0053]], [[SCC-CAP-0051]].

**Étapes détaillées.**
1. Nettoyer le livrable ([[SCC-SKILL-0032]]) ; vérifier « uniquement code/docs/config ».
2. `git init -b main` ; `.gitignore` en place ; **revoir les fichiers stagés**.
3. Commit conventionnel (`feat(<nom>): …`) avec le *trailer* requis.
4. **Validation humaine** du push.
5. `gh repo create serorcreative/SCC_<NOM> --private --source . --push`.
6. Vérifier l'état distant (branche, visibilité `PRIVATE`, suivi).

**Points de contrôle.** Aucune pollution/secret/donnée réelle dans les fichiers
stagés ; **push explicitement validé par un humain** ; dépôt **privé** par défaut.
**Critères de réussite.** Dépôt privé poussé, `main → origin/main`, état vérifié.
**Exceptions.** Fichier sensible détecté → arrêt et correction ; visibilité publique
souhaitée → **ADR** obligatoire ([[SCC-WF-0015]]).
**Doctrines liées.** [[SCC-DOC-0008]], [[SCC-DOC-0023]], [[SCC-DOC-0027]].
**ADR liés.** Aucun à ce jour.
