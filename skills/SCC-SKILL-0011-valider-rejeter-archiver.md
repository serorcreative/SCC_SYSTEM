# SCC-SKILL-0011 — Valider / rejeter / archiver un objet

| Champ | Valeur |
|-------|--------|
| **Identifiant** | SCC-SKILL-0011 |
| **Famille** | C — Mémoriser |
| **Moteur(s) concerné(s)** | SCC_MEMORY |
| **Niveau de maturité** | Opérationnel |
| **Version** | 1.0 |

**Objectif.** Faire évoluer le statut d'un objet dans son cycle de vie.

**Description.** Méthode de décision sur un objet mémoire : validation, rejet ou
archivage, tracée dans l'historique. La validation conditionne la consolidation.

**Capacités utilisées.** [[SCC-CAP-0020]], [[SCC-CAP-0018]].
**Doctrines concernées.** [[SCC-DOC-0018]], [[SCC-DOC-0006]], [[SCC-DOC-0016]].
**Prérequis.** Objet existant en mémoire.
**Entrées.** Un identifiant d'objet + un statut cible.
**Sorties.** L'objet au nouveau statut + un événement d'historique.

**Procédure générale.**
1. Récupérer l'objet.
2. Appliquer la transition de statut ([[SCC-CAP-0020]]).
3. Consigner l'événement ([[SCC-CAP-0018]]) et persister.

**Critères de réussite.** Statut mis à jour ; transition consignée ; objet validé
éligible à la consolidation.
**Limites.** MEMORY V1 n'impose pas encore les transitions canoniques de la Fondation
([[SCC-CAP-0044]] ; RF-006).
**Invocation (BrainAI / Agents).** `valider(id)` / `rejeter(id)` / `archiver(id)`.
**Exemples d'utilisation.** Valider une décision pour qu'elle soit consolidée en
connaissance.
