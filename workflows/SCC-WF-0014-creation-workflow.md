# SCC-WF-0014 — Création d'un Workflow

| Champ | Valeur |
|-------|--------|
| **Identifiant** | SCC-WF-0014 |
| **Domaine** | C — Gouvernance & Décision |
| **Moteurs SCC concernés** | aucun (référentiel `00_SYSTEM/workflows`) |
| **Acteurs concernés** | architecte (humain) + assistant IA |
| **Déclencheur** | un objectif métier récurrent à formaliser en plan |
| **Niveau de maturité** | Établi |
| **Version** | 1.0 |

**Objectif.** Cataloguer un Workflow (COMMENT des Skills s'enchaînent pour un but).

**Description.** Plan d'ajout d'une fiche de Workflow : composition ordonnée de
Skills, points de contrôle, exceptions — un plan d'exécution pour BrainAI.

**Préconditions.** Les Skills composés existent au catalogue.
**Postconditions.** Workflow `SCC-WF-NNNN` catalogué et indexé.
**Entrées.** L'objectif métier + la séquence de Skills envisagée.
**Sorties.** Une fiche de Workflow + index à jour.

**Skills utilisés.** [[SCC-SKILL-0042]], [[SCC-SKILL-0039]].
**Capacités utilisées.** [[SCC-CAP-0053]].

**Étapes détaillées.**
1. Attribuer le prochain `SCC-WF-NNNN` libre.
2. Renseigner `WORKFLOW_TEMPLATE.md` (déclencheur, pré/postconditions, étapes,
   points de contrôle, exceptions).
3. Composer des `[[SCC-SKILL-…]]` existants ; expliciter les **validations humaines**.
4. Classer en famille métier ; mettre à jour l'index ; vérifier les liens.

**Points de contrôle.** Le Workflow compose des Skills **existants** ; les
validations humaines obligatoires sont explicites ; liens résolus.
**Critères de réussite.** Fiche complète, exécutable (étapes + contrôles +
exceptions), classée, indexée.
**Exceptions.** Skill manquant → créer d'abord le Skill ([[SCC-WF-0013]]).
**Doctrines liées.** [[SCC-DOC-0004]], [[SCC-DOC-0015]], [[SCC-DOC-0016]].
**ADR liés.** Requis si la classification des workflows change.
