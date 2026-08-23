# SCC-WF-0004 — Création d'un moteur SCC

| Champ | Valeur |
|-------|--------|
| **Identifiant** | SCC-WF-0004 |
| **Domaine** | B — Construction & Livraison |
| **Moteurs SCC concernés** | le nouveau composant + SCC_FOUNDATION (référence) |
| **Acteurs concernés** | architecte principal (humain) + assistant IA |
| **Déclencheur** | décision de construire un nouveau composant SCC |
| **Niveau de maturité** | Établi |
| **Version** | 1.0 |

**Objectif.** Concevoir, construire et livrer un nouveau moteur conforme au standard.

**Description.** Plan de bout en bout : figer le périmètre, concevoir, implémenter,
tester, documenter, livrer — selon le modèle de module.

**Préconditions.** Besoin identifié ; place dans le flux/écosystème connue.
**Postconditions.** Un dépôt privé `SCC_<NOM>` livré, testé, documenté, poussé.
**Entrées.** Une intention de composant.
**Sorties.** Un composant V1 stable + rapport final.

**Skills utilisés.** [[SCC-SKILL-0038]], [[SCC-SKILL-0031]], [[SCC-SKILL-0032]],
[[SCC-SKILL-0039]].
**Capacités utilisées.** [[SCC-CAP-0049]], [[SCC-CAP-0051]], [[SCC-CAP-0052]],
[[SCC-CAP-0053]].

**Étapes détaillées.**
1. *(humain)* Figer le périmètre (rôle, entrées, sorties, contrats) — [[SCC-WF-0010]]
   pour la revue de conception.
2. Concevoir avant d'implémenter ([[SCC-DOC-0004]]) ; suivre `SCC_MODULE_TEMPLATE.md`.
3. Construire (src-layout, façade, CLI) et tester (unitaire+intégration+CLI, verts).
4. Documenter (`README` + `docs/`).
5. Nettoyer ([[SCC-SKILL-0032]]) et passer la revue ([[SCC-SKILL-0031]]).
6. Publier ([[SCC-WF-0005]]) après **validation humaine**.

**Points de contrôle.** Périmètre figé **avant** code ; tests **verts** avant revue ;
revue satisfaite avant publication ; **push validé par un humain**.
**Critères de réussite.** Checklist de `SCC_MODULE_TEMPLATE.md` §9 satisfaite ;
dépôt privé poussé ; aucun moteur gelé modifié.
**Exceptions.** Tests rouges → retour construction ; revue refusée → corrections ;
décision structurante → [[SCC-WF-0015]] (ADR).
**Doctrines liées.** [[SCC-DOC-0004]], [[SCC-DOC-0008]], [[SCC-DOC-0013]],
[[SCC-DOC-0014]], [[SCC-DOC-0015]].
**ADR liés.** Aucun à ce jour.
