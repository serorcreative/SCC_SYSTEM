# SCC-SKILL-0035 — Migrer une primitive partagée vers la Fondation

| Champ | Valeur |
|-------|--------|
| **Identifiant** | SCC-SKILL-0035 |
| **Famille** | H — Fonder & Migrer |
| **Moteur(s) concerné(s)** | Cible : un moteur, vers SCC_FOUNDATION |
| **Niveau de maturité** | Planifié |
| **Version** | 1.0 |

**Objectif.** Remplacer une brique dupliquée d'un moteur par la primitive commune de
la Fondation.

**Description.** Méthode de migration douce d'une primitive (rapport, horloge,
identifiants, empreintes) vers la Fondation, par petits pas rétrocompatibles et
testés — dans un chantier dédié.

**Capacités utilisées.** [[SCC-CAP-0045]], [[SCC-CAP-0047]], [[SCC-CAP-0041]].
**Doctrines concernées.** [[SCC-DOC-0011]], [[SCC-DOC-0012]], [[SCC-DOC-0028]].
**Prérequis.** Chantier de migration ouvert ; tests verts avant migration.
**Entrées.** La primitive locale à remplacer.
**Sorties.** Le moteur utilisant la primitive commune, tests verts, sans régression.

**Procédure générale.**
1. Ouvrir un chantier dédié (le moteur cesse d'être « gelé » pour ce chantier).
2. Remplacer la primitive locale par celle de la Fondation (drop-in).
3. Adapter les tests ; garantir l'absence de régression.
4. Consigner l'impact (ex. SHA-1 → SHA-256 ⇒ réindexation) ; livrer et versionner.

**Critères de réussite.** Primitive commune adoptée ; tests verts ; aucun changement
de comportement non documenté.
**Limites.** `Planifié` : aucune migration réalisée à ce jour ; empreintes rupteur
(RF-004).
**Invocation (BrainAI / Agents).** procédure de chantier (humain + assistant), non
une action runtime.
**Exemples d'utilisation.** Migrer `Report`/`Check` d'un moteur vers
`scc_foundation.report` (RF-001).
