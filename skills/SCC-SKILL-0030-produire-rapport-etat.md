# SCC-SKILL-0030 — Produire un rapport d'état

| Champ | Valeur |
|-------|--------|
| **Identifiant** | SCC-SKILL-0030 |
| **Famille** | G — Vérifier |
| **Moteur(s) concerné(s)** | Tous |
| **Niveau de maturité** | Opérationnel |
| **Version** | 1.0 |

**Objectif.** Rendre compte de l'état d'un composant en JSON (machine) et Markdown
(humain).

**Description.** Méthode de reporting : synthèse de volumétrie, vérifications et
statistiques, selon le contrat de rapport commun.

**Capacités utilisées.** [[SCC-CAP-0052]].
**Doctrines concernées.** [[SCC-DOC-0013]], [[SCC-DOC-0016]].
**Prérequis.** Une exécution réalisée.
**Entrées.** L'état d'un composant.
**Sorties.** Un rapport JSON + un rapport Markdown.

**Procédure générale.**
1. Collecter volumétrie et vérifications du composant.
2. Composer le payload JSON et le rendu Markdown ([[SCC-CAP-0052]]).
3. Écrire les deux formats.

**Critères de réussite.** Rapport lisible (humain) et exploitable (machine) ;
statistiques exactes.
**Limites.** Contenu propre à chaque moteur ; format commun non encore unifié via la
Fondation (RF-001).
**Invocation (BrainAI / Agents).** `rapporter(composant)` → rapports JSON+MD ;
supervision par BrainAI.
**Exemples d'utilisation.** Produire le rapport d'état de la connaissance après
consolidation.
