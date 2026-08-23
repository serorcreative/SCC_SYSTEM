# SCC-AGENT-0019 — API

| Champ | Valeur |
|-------|--------|
| **Identifiant** | SCC-AGENT-0019 |
| **Famille** | 5 — Exécution & Interface |
| **Niveau d'autonomie** | A2 — Exécutant supervisé |
| **Niveau de confiance requis** | T2 |
| **Moteurs SCC concernés** | futur `08_API` (expose les moteurs) |
| **Version** | 1.0 |

**Mission.** Exposer les capacités et résultats de SCC à des consommateurs externes,
de façon contractuelle et sûre.

**Responsabilités.** Interface d'accès (recherche, raisonnement, rapports) ; respect
des contrats de sortie ; contrôle d'accès ; estampillage de compatibilité.

**Périmètre d'action.** L'exposition des services SCC. **Hors périmètre** : la logique
cognitive (Cognition) et l'orchestration interne (Orchestrateur).

**Permissions.** Lire les sorties de contrat ; exposer des points d'accès ; appliquer
le contrôle d'accès ; ne modifie pas les moteurs ni la connaissance.

**Limites.** Lecture seule des connaissances ([[SCC-DOC-0007]]) ; aucune donnée
sensible exposée ([[SCC-DOC-0023]]) ; vérifie la compatibilité de schéma.

**Compétences (Skills).** [[SCC-SKILL-0034]], [[SCC-SKILL-0021]], [[SCC-SKILL-0020]].
**Capacités (Capabilities).** [[SCC-CAP-0049]], [[SCC-CAP-0032]], [[SCC-CAP-0029]].
**Workflows exécutables.** sert [[SCC-WF-0002]], [[SCC-WF-0003]].
**Doctrines applicables.** [[SCC-DOC-0002]], [[SCC-DOC-0007]], [[SCC-DOC-0017]],
[[SCC-DOC-0023]].
**ADR liés.** Requis à la conception de `08_API` (contrats d'exposition).

**Interactions.** Consomme **Raisonnement/Connaissance** ; sert le **Superviseur
(BrainAI)** et les applications ; sécurisé par **Sécurité**.
**Conditions d'escalade.** Exposition d'un nouveau contrat → Architecte + Gardien de
la Fondation ; risque d'accès → Sécurité.
**Exemples d'utilisation.** Exposer une recherche de connaissance ; servir une réponse
ancrée à une application.
