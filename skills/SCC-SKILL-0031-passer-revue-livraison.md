# SCC-SKILL-0031 — Passer la revue de livraison

| Champ | Valeur |
|-------|--------|
| **Identifiant** | SCC-SKILL-0031 |
| **Famille** | G — Vérifier |
| **Moteur(s) concerné(s)** | Transverse (gouvernance) |
| **Niveau de maturité** | Opérationnel |
| **Version** | 1.0 |

**Objectif.** Contrôler qu'une livraison satisfait tous les axes de qualité.

**Description.** Méthode d'application de la checklist officielle de revue avant toute
livraison, sur ses dix axes.

**Capacités utilisées.** [[SCC-CAP-0053]], [[SCC-CAP-0051]].
**Doctrines concernées.** [[SCC-DOC-0013]], [[SCC-DOC-0014]], [[SCC-DOC-0015]].
**Prérequis.** Un livrable prêt (code/docs/tests).
**Entrées.** Un composant ou un chantier à livrer.
**Sorties.** Un verdict de revue (accepté / à corriger / refusé).

**Procédure générale.**
1. Parcourir les dix axes de `SCC_REVIEW_CHECKLIST.md`.
2. Cocher/justifier chaque item ; consigner les écarts.
3. Rendre le verdict et, si besoin, ouvrir des corrections ou un ADR.

**Critères de réussite.** Tous les axes satisfaits ou justifiés ; verdict tracé.
**Limites.** Revue documentaire/manuelle ; automatisation partielle possible plus tard.
**Invocation (BrainAI / Agents).** `revue(livrable)` → verdict structuré.
**Exemples d'utilisation.** Valider la livraison d'un nouveau module avant push.
