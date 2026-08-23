# SCC-SKILL-0041 — Formaliser une doctrine

| Champ | Valeur |
|-------|--------|
| **Identifiant** | SCC-SKILL-0041 |
| **Famille** | I — Gouverner & Livrer |
| **Moteur(s) concerné(s)** | Transverse (gouvernance) |
| **Niveau de maturité** | Opérationnel |
| **Version** | 1.0 |

**Objectif.** Rendre explicite et opposable une règle implicite de l'architecture.

**Description.** Méthode de rédaction d'une doctrine : capturer une pratique validée
en un document structuré (règle, exemples, contre-exemples, impacts).

**Capacités utilisées.** [[SCC-CAP-0053]].
**Doctrines concernées.** [[SCC-DOC-0019]], [[SCC-DOC-0030]], [[SCC-DOC-0015]].
**Prérequis.** Une pratique déjà validée implicitement.
**Entrées.** La pratique à formaliser.
**Sorties.** Une doctrine `SCC-DOC-NNNN` + mise à jour de `DOCTRINES_INDEX.md`.

**Procédure générale.**
1. Attribuer le prochain `SCC-DOC-NNNN` libre.
2. Renseigner la structure doctrinale (objectif, justification, **règle**, exemples,
   contre-exemples, impacts, liens).
3. Mettre à jour l'index ; tracer par ADR si structurant.

**Critères de réussite.** Doctrine claire, opposable, liée ; index à jour.
**Limites.** Ne doit pas contredire la Constitution (au plus l'appliquer/préciser).
**Invocation (BrainAI / Agents).** `formaliser_doctrine(pratique)` → doctrine.
**Exemples d'utilisation.** Formaliser une nouvelle règle découverte lors d'un
chantier.
