# SCC-WF-0015 — Création d'un ADR

| Champ | Valeur |
|-------|--------|
| **Identifiant** | SCC-WF-0015 |
| **Domaine** | C — Gouvernance & Décision |
| **Moteurs SCC concernés** | aucun (référentiel `00_SYSTEM/decisions`) |
| **Acteurs concernés** | architecte principal (humain, décideur) + assistant IA |
| **Déclencheur** | une décision d'architecture structurante à acter |
| **Niveau de maturité** | Défini |
| **Version** | 1.0 |

**Objectif.** Consigner durablement une décision d'architecture structurante.

**Description.** Plan de rédaction d'un ADR : contexte, options, décision,
conséquences — mémoire immuable des décisions.

**Préconditions.** Décision structurante identifiée (rupture, version majeure,
composant, convention, passage public).
**Postconditions.** ADR `ADR-NNNN` créé et référencé ; décision traçable.
**Entrées.** Le contexte et les options.
**Sorties.** Un ADR + mise à jour de l'index `decisions/README.md`.

**Skills utilisés.** [[SCC-SKILL-0039]].
**Capacités utilisées.** [[SCC-CAP-0053]].

**Étapes détaillées.**
1. Attribuer le prochain `ADR-NNNN` (jamais réattribué ; `ADR-0000` = méta).
2. Rédiger selon `SCC_DECISION_RECORD.md` ; statut « Proposé ».
3. *(humain)* Décider ⇒ statut « Accepté » / « Rejeté ».
4. Lier doctrines/composants ; mettre à jour l'index `decisions/README.md`.

**Points de contrôle.** Numéro unique ; contenu immuable une fois « Accepté » ;
liens et statut cohérents ; **décision prononcée par un humain**.
**Critères de réussite.** ADR complet, numéroté, lié, statué.
**Exceptions.** Révision ultérieure → **nouvel** ADR « Remplace » l'ancien (jamais de
réécriture) ([[SCC-DOC-0019]]).
**Doctrines liées.** [[SCC-DOC-0009]], [[SCC-DOC-0019]].
**ADR liés.** `ADR-0000` (adoption du processus, à matérialiser).
