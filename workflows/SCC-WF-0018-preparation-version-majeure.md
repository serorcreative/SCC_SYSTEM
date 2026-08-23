# SCC-WF-0018 — Préparation d'une version majeure

| Champ | Valeur |
|-------|--------|
| **Identifiant** | SCC-WF-0018 |
| **Domaine** | D — Qualité & Release |
| **Moteurs SCC concernés** | le composant + les consommateurs de son contrat |
| **Acteurs concernés** | architecte principal (humain) + assistant IA |
| **Déclencheur** | une rupture de contrat assumée est nécessaire |
| **Niveau de maturité** | Planifié |
| **Version** | 1.0 |

**Objectif.** Introduire une rupture de contrat de façon explicite, planifiée et
compatible avec la migration des consommateurs.

**Description.** Plan de version majeure : ADR, nouvelle `SCHEMA_VERSION` majeure,
stratégie de dépréciation et de migration des consommateurs.

**Préconditions.** Rupture inévitable justifiée ; consommateurs recensés.
**Postconditions.** Nouveau majeur publié ; ancien déprécié avec période de grâce ;
migration documentée.
**Entrées.** La rupture envisagée + la carte des consommateurs.
**Sorties.** Version majeure + ADR + plan de migration + changelog.

**Skills utilisés.** [[SCC-SKILL-0039]], [[SCC-SKILL-0040]], [[SCC-SKILL-0034]],
[[SCC-SKILL-0038]].
**Capacités utilisées.** [[SCC-CAP-0046]], [[SCC-CAP-0053]].

**Étapes détaillées.**
1. Rédiger l'ADR de rupture ([[SCC-WF-0015]]) : contexte, options, décision, impacts.
2. Incrémenter le **majeur** de `SCHEMA_VERSION` ; documenter les changements rupteurs.
3. Déprécier l'ancien contrat avec période de grâce ([[SCC-SKILL-0040]]).
4. Fournir le guide de migration des consommateurs ([[SCC-SKILL-0034]]).
5. Publier après **validation humaine** ; consigner au changelog.

**Points de contrôle.** Rupture **jamais silencieuse** ; ADR obligatoire ; période de
grâce respectée ; consommateurs prévenus.
**Critères de réussite.** Majeur publié ; incompatibilités explicites et détectables ;
migration possible pour tous les consommateurs.
**Exceptions.** Consommateur incapable de migrer → allonger la période de grâce ;
rupture non justifiée → abandon.
**Doctrines liées.** [[SCC-DOC-0017]], [[SCC-DOC-0010]], [[SCC-DOC-0009]], [[SCC-DOC-0011]].
**ADR liés.** Obligatoire (rupture de contrat).
