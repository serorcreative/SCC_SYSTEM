# SCC-WF-0013 — Création d'un Skill

| Champ | Valeur |
|-------|--------|
| **Identifiant** | SCC-WF-0013 |
| **Domaine** | C — Gouvernance & Décision |
| **Moteurs SCC concernés** | aucun (référentiel `00_SYSTEM/skills`) |
| **Acteurs concernés** | architecte (humain) + assistant IA |
| **Déclencheur** | un savoir-faire (procédure) à documenter |
| **Niveau de maturité** | Établi |
| **Version** | 1.0 |

**Objectif.** Cataloguer un Skill (COMMENT une capacité est réalisée).

**Description.** Plan d'ajout d'une fiche de Skill : procédure référençant des
capacités, classée en famille verbale.

**Préconditions.** Les capacités mobilisées existent au catalogue.
**Postconditions.** Skill `SCC-SKILL-NNNN` catalogué et indexé.
**Entrées.** La méthode à formaliser.
**Sorties.** Une fiche de Skill + index à jour.

**Skills utilisés.** [[SCC-SKILL-0042]].
**Capacités utilisées.** [[SCC-CAP-0053]].

**Étapes détaillées.**
1. Attribuer le prochain `SCC-SKILL-NNNN` libre.
2. Renseigner `SKILL_TEMPLATE.md` (procédure numérotée, capacités utilisées,
   critères de réussite, invocation).
3. Relier aux `[[SCC-CAP-…]]` et `[[SCC-DOC-…]]` ; classer en famille verbale.
4. Mettre à jour l'index et la répartition ; vérifier les liens.

**Points de contrôle.** Le Skill référence des capacités **existantes** ; procédure
claire ; invocation exprimée (préparation BrainAI).
**Critères de réussite.** Fiche complète, classée, indexée, liens résolus.
**Exceptions.** Capacité manquante → créer d'abord la capacité ([[SCC-WF-0012]]).
**Doctrines liées.** [[SCC-DOC-0004]], [[SCC-DOC-0030]], [[SCC-DOC-0016]].
**ADR liés.** Aucun à ce jour.
