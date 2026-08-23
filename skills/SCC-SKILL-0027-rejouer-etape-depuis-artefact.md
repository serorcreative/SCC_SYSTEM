# SCC-SKILL-0027 — Rejouer une étape depuis un artefact

| Champ | Valeur |
|-------|--------|
| **Identifiant** | SCC-SKILL-0027 |
| **Famille** | F — Orchestrer |
| **Moteur(s) concerné(s)** | SCC_ORCHESTRATOR (+ moteur ciblé) |
| **Niveau de maturité** | Préparé |
| **Version** | 1.0 |

**Objectif.** Reprendre la chaîne à une étape, à partir d'un artefact de contrat
existant.

**Description.** Méthode de reprise : au lieu de tout réexécuter, on repart d'un
fichier de contrat déjà produit (ex. `candidates.jsonl`) et on relance l'étape aval.

**Capacités utilisées.** [[SCC-CAP-0049]], puis la capacité de l'étape ciblée.
**Doctrines concernées.** [[SCC-DOC-0002]], [[SCC-DOC-0003]], [[SCC-DOC-0025]].
**Prérequis.** L'artefact de contrat de l'étape amont existe et est valide.
**Entrées.** Un artefact de contrat + l'étape à rejouer.
**Sorties.** L'artefact de l'étape suivante + rapport.

**Procédure générale.**
1. Vérifier la validité de l'artefact d'entrée (contrat, tolérance de lecture).
2. Instancier le moteur de l'étape ciblée avec cet artefact en entrée.
3. Exécuter l'étape et produire sa sortie.

**Critères de réussite.** L'étape produit une sortie cohérente sans réexécuter
l'amont ; contrats respectés.
**Limites.** Reprise manuelle en V1 (pas de gestion de dépendances/état automatique).
**Invocation (BrainAI / Agents).** `rejouer(depuis=<artefact>, étape=<nom>)`.
**Exemples d'utilisation.** Reconsolider la connaissance à partir d'un `memory.json`
existant, sans réingérer.
