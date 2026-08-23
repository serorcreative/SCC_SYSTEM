# SCC-SKILL-0036 — Étendre un vocabulaire via le registre

| Champ | Valeur |
|-------|--------|
| **Identifiant** | SCC-SKILL-0036 |
| **Famille** | H — Fonder & Migrer |
| **Moteur(s) concerné(s)** | SCC_FOUNDATION (cible : tous) |
| **Niveau de maturité** | Préparé |
| **Version** | 1.0 |

**Objectif.** Ajouter une valeur à un vocabulaire (relation, statut, préfixe…) sans
modifier le cœur.

**Description.** Méthode d'extension par enregistrement : le `Registry` accueille de
nouvelles entrées, respectant le principe ouvert-fermé.

**Capacités utilisées.** [[SCC-CAP-0047]].
**Doctrines concernées.** [[SCC-DOC-0026]], [[SCC-DOC-0024]].
**Prérequis.** Le vocabulaire cible expose un registre.
**Entrées.** Une clé + une valeur à enregistrer.
**Sorties.** Le vocabulaire étendu, disponible sans recompilation du cœur.

**Procédure générale.**
1. Identifier le registre concerné (relations, statuts, préfixes…).
2. Enregistrer la nouvelle entrée ([[SCC-CAP-0047]]) — sans écraser sauf intention
   explicite.
3. Documenter l'ajout et, si structurant, ouvrir un ADR.

**Critères de réussite.** Nouvelle entrée disponible ; cœur inchangé ; pas de
collision non voulue.
**Limites.** `Préparé` : registres offerts par la Fondation, non encore branchés aux
moteurs.
**Invocation (BrainAI / Agents).** `enregistrer(registre, clé, valeur)`.
**Exemples d'utilisation.** Ajouter un nouveau type de relation métier.
