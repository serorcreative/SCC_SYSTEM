# SCC-WF-0016 — Validation qualité

| Champ | Valeur |
|-------|--------|
| **Identifiant** | SCC-WF-0016 |
| **Domaine** | D — Qualité & Release |
| **Moteurs SCC concernés** | le composant/livrable évalué |
| **Acteurs concernés** | revieweur (humain) + assistant IA |
| **Déclencheur** | un livrable candidat à la livraison |
| **Niveau de maturité** | Établi |
| **Version** | 1.0 |

**Objectif.** Garantir qu'un livrable satisfait tous les axes de qualité avant
livraison.

**Description.** Plan d'assurance qualité : tests verts, nettoyage, revue sur les dix
axes, verdict.

**Préconditions.** Livrable construit et documenté.
**Postconditions.** Verdict de qualité prononcé (accepté / à corriger / refusé).
**Entrées.** Un composant ou chantier à valider.
**Sorties.** Un verdict de revue tracé.

**Skills utilisés.** [[SCC-SKILL-0032]], [[SCC-SKILL-0029]], [[SCC-SKILL-0031]],
[[SCC-SKILL-0030]].
**Capacités utilisées.** [[SCC-CAP-0051]], [[SCC-CAP-0052]], [[SCC-CAP-0053]].

**Étapes détaillées.**
1. Exécuter tous les tests → **tous verts** ; aucune régression.
2. Vérifier l'intégrité éventuelle des données produites ([[SCC-SKILL-0029]]).
3. Nettoyer le livrable ([[SCC-SKILL-0032]]).
4. Passer la checklist de revue sur ses dix axes ([[SCC-SKILL-0031]]).
5. Prononcer le verdict.

**Points de contrôle.** Tests **verts** obligatoires ; aucune pollution/secret/donnée
réelle ; dix axes satisfaits ou justifiés.
**Critères de réussite.** Verdict « accepté » possible uniquement si tous les axes
sont satisfaits.
**Exceptions.** Un axe non satisfait → « à corriger » + retour construction ;
violation doctrinale → refus.
**Doctrines liées.** [[SCC-DOC-0014]], [[SCC-DOC-0013]], [[SCC-DOC-0027]], [[SCC-DOC-0023]].
**ADR liés.** Aucun à ce jour.
