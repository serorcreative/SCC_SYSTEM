# SCC-SKILL-0039 — Rédiger un ADR

| Champ | Valeur |
|-------|--------|
| **Identifiant** | SCC-SKILL-0039 |
| **Famille** | I — Gouverner & Livrer |
| **Moteur(s) concerné(s)** | Transverse (gouvernance) |
| **Niveau de maturité** | Opérationnel |
| **Version** | 1.0 |

**Objectif.** Consigner une décision d'architecture structurante.

**Description.** Méthode de rédaction d'un Architecture Decision Record : contexte,
options, décision, conséquences, selon le modèle officiel.

**Capacités utilisées.** [[SCC-CAP-0053]].
**Doctrines concernées.** [[SCC-DOC-0009]], [[SCC-DOC-0019]].
**Prérequis.** Une décision structurante à acter.
**Entrées.** Le contexte et les options de la décision.
**Sorties.** Un ADR numéroté dans `00_SYSTEM/decisions/` + mise à jour de l'index.

**Procédure générale.**
1. Attribuer le prochain `ADR-NNNN` (jamais réattribué).
2. Renseigner le gabarit de `SCC_DECISION_RECORD.md` (statut « Proposé » puis
   « Accepté »).
3. Lier doctrines/composants ; mettre à jour l'index `decisions/README.md`.

**Critères de réussite.** ADR complet, numéroté, lié ; décision traçable et immuable.
**Limites.** Le dossier `decisions/` sera matérialisé au premier ADR réel.
**Invocation (BrainAI / Agents).** `rédiger_adr(décision)` → ADR.
**Exemples d'utilisation.** Acter le passage d'un dépôt en public ; acter une version
de schéma majeure.
