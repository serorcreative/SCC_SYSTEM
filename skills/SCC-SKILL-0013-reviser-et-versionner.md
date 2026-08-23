# SCC-SKILL-0013 — Réviser et versionner un objet

| Champ | Valeur |
|-------|--------|
| **Identifiant** | SCC-SKILL-0013 |
| **Famille** | C — Mémoriser |
| **Moteur(s) concerné(s)** | SCC_MEMORY |
| **Niveau de maturité** | Opérationnel |
| **Version** | 1.0 |

**Objectif.** Modifier le contenu d'un objet en conservant l'historique des versions.

**Description.** Méthode de révision : remplacement du contenu, recalcul d'empreinte,
incrément de version et consignation d'une révision.

**Capacités utilisées.** [[SCC-CAP-0017]], [[SCC-CAP-0018]].
**Doctrines concernées.** [[SCC-DOC-0017]], [[SCC-DOC-0006]].
**Prérequis.** Objet existant.
**Entrées.** Un identifiant d'objet + un nouveau contenu.
**Sorties.** L'objet versionné + une révision + un événement.

**Procédure générale.**
1. Comparer le nouveau contenu à l'existant (normalisé).
2. Si différent : remplacer, recalculer l'empreinte, incrémenter la version
   ([[SCC-CAP-0017]]).
3. Consigner la révision et l'événement ([[SCC-CAP-0018]]).

**Critères de réussite.** Version incrémentée seulement en cas de changement réel ;
historique de révisions complet.
**Limites.** Version = évolution du **contenu** (pas des métadonnées seules).
**Invocation (BrainAI / Agents).** `réviser(id, contenu)` → objet versionné.
**Exemples d'utilisation.** Corriger la formulation d'une doctrine en conservant sa
version antérieure.
