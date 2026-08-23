# SCC-SKILL-0026 — Exécuter un tour de cerveau complet

| Champ | Valeur |
|-------|--------|
| **Identifiant** | SCC-SKILL-0026 |
| **Famille** | F — Orchestrer |
| **Moteur(s) concerné(s)** | SCC_ORCHESTRATOR (+ les 5 moteurs) |
| **Niveau de maturité** | Opérationnel |
| **Version** | 1.0 |

**Objectif.** Enchaîner la chaîne complète, d'une source jusqu'au raisonnement.

**Description.** Méthode maîtresse : orchestration `Ingérer → Extraire → Mémoriser →
Consolider → Raisonner`, en process, sans modifier les moteurs, avec rapport final.

**Capacités utilisées.** [[SCC-CAP-0038]], [[SCC-CAP-0039]], [[SCC-CAP-0040]] et les
familles A→E.
**Doctrines concernées.** [[SCC-DOC-0003]], [[SCC-DOC-0002]], [[SCC-DOC-0028]].
**Prérequis.** Les cinq moteurs présents et importables.
**Entrées.** Une source (ou une source de démonstration).
**Sorties.** Tous les artefacts de contrat + un rapport d'orchestration.

**Procédure générale.**
1. Localiser et charger les façades ([[SCC-CAP-0039]]).
2. Exécuter chaque étage dans un espace isolé ([[SCC-SKILL-0028]]), en passant le
   fichier de contrat au suivant.
3. Valider la mémoire (politique) pour alimenter la connaissance.
4. Produire le rapport final ([[SCC-CAP-0038]]).

**Critères de réussite.** Les cinq étages `ok` ; tous les artefacts produits ;
réponses de raisonnement citées et tracées.
**Limites.** Exécution déclenchée ; validation mémoire automatique en démonstration
(acte humain en production).
**Invocation (BrainAI / Agents).** `tour_de_cerveau(source)` — Workflow racine que
BrainAI compose et supervise.
**Exemples d'utilisation.** Traiter un corpus de bout en bout et interroger le résultat.
