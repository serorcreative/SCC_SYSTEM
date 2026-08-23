# SCC-SKILL-0014 — Lier deux objets

| Champ | Valeur |
|-------|--------|
| **Identifiant** | SCC-SKILL-0014 |
| **Famille** | C — Mémoriser |
| **Moteur(s) concerné(s)** | SCC_MEMORY |
| **Niveau de maturité** | Opérationnel |
| **Version** | 1.0 |

**Objectif.** Établir une relation typée dirigée entre deux objets de mémoire.

**Description.** Méthode de création de lien (ex. `derived_from`), avec protection
contre l'auto-lien et les doublons — ces liens deviennent des relations de
connaissance en aval.

**Capacités utilisées.** [[SCC-CAP-0021]], [[SCC-CAP-0018]].
**Doctrines concernées.** [[SCC-DOC-0018]], [[SCC-DOC-0016]].
**Prérequis.** Les deux objets existent.
**Entrées.** Deux identifiants + un type de relation.
**Sorties.** Un lien dirigé + un événement d'historique.

**Procédure générale.**
1. Vérifier l'existence des deux objets et l'absence d'auto-lien.
2. Créer le lien typé ([[SCC-CAP-0021]]).
3. Consigner l'événement ([[SCC-CAP-0018]]).

**Critères de réussite.** Lien créé sans doublon ; rétro-lien calculable ; événement
tracé.
**Limites.** Liens créés explicitement (pas d'inférence automatique en mémoire).
**Invocation (BrainAI / Agents).** `lier(source, cible, relation)` → lien créé.
**Exemples d'utilisation.** Marquer qu'une décision dérive d'une doctrine.
