# SCC-WF-0009 — Création d'un chantier documentaire

| Champ | Valeur |
|-------|--------|
| **Identifiant** | SCC-WF-0009 |
| **Domaine** | C — Gouvernance & Décision |
| **Moteurs SCC concernés** | aucun (référentiel `00_SYSTEM`) |
| **Acteurs concernés** | architecte (humain) + assistant IA |
| **Déclencheur** | besoin de produire un corpus documentaire officiel |
| **Niveau de maturité** | Établi |
| **Version** | 1.0 |

**Objectif.** Produire un corpus documentaire cohérent (gouvernance, doctrines,
catalogues…) sans code ni dépôt.

**Description.** Plan de chantier purement documentaire : cadrer, produire des
documents structurés interconnectés, vérifier la cohérence, rapporter.

**Préconditions.** Objectif documentaire clair ; emplacement dans `00_SYSTEM/`.
**Postconditions.** Corpus complet, cohérent, indexé et interconnecté.
**Entrées.** Un objectif documentaire + une liste de documents attendus.
**Sorties.** Les documents + index + rapport final.

**Skills utilisés.** [[SCC-SKILL-0041]], [[SCC-SKILL-0042]], [[SCC-SKILL-0039]].
**Capacités utilisées.** [[SCC-CAP-0053]].

**Étapes détaillées.**
1. Cadrer le périmètre et le gabarit ([[SCC-DOC-0004]]).
2. Produire chaque document au format retenu, avec identifiants et liens croisés.
3. Créer/mettre à jour l'index et la classification.
4. Vérifier la cohérence (liens résolus, numérotation, absence de doublon).
5. Présenter le rapport final.

**Points de contrôle.** Numérotation séquentielle sans trou ; tous les liens
résolvent ; aucune duplication ; référence à la Constitution/gouvernance.
**Critères de réussite.** Corpus complet, cohérent, indexé ; contraintes respectées
(aucun code/dépôt/donnée réelle).
**Exceptions.** Décision structurante → [[SCC-WF-0015]] (ADR) ; nouvelle règle
découverte → [[SCC-WF-0011]] (doctrine).
**Doctrines liées.** [[SCC-DOC-0015]], [[SCC-DOC-0013]], [[SCC-DOC-0030]].
**ADR liés.** Aucun à ce jour.
