# SCC-WF-0011 — Création d'une doctrine

| Champ | Valeur |
|-------|--------|
| **Identifiant** | SCC-WF-0011 |
| **Domaine** | C — Gouvernance & Décision |
| **Moteurs SCC concernés** | aucun (référentiel `00_SYSTEM/doctrines`) |
| **Acteurs concernés** | architecte (humain) + assistant IA |
| **Déclencheur** | une pratique validée à rendre explicite et opposable |
| **Niveau de maturité** | Établi |
| **Version** | 1.0 |

**Objectif.** Formaliser une règle implicite en doctrine officielle.

**Description.** Plan de rédaction et d'intégration d'une doctrine au corpus normatif.

**Préconditions.** Pratique déjà validée implicitement ; ne contredit pas la
Constitution.
**Postconditions.** Doctrine `SCC-DOC-NNNN` intégrée et indexée.
**Entrées.** La pratique à formaliser.
**Sorties.** Une doctrine + index à jour.

**Skills utilisés.** [[SCC-SKILL-0041]], [[SCC-SKILL-0039]].
**Capacités utilisées.** [[SCC-CAP-0053]].

**Étapes détaillées.**
1. Attribuer le prochain `SCC-DOC-NNNN` libre.
2. Rédiger (objectif, justification, **règle**, exemples, contre-exemples, impacts,
   liens) ([[SCC-SKILL-0041]]).
3. Mettre à jour `DOCTRINES_INDEX.md`.
4. Tracer par ADR si structurant.

**Points de contrôle.** Cohérence avec la Constitution (application, non
contradiction) ; règle vérifiable ; liens résolus.
**Critères de réussite.** Doctrine claire, opposable, indexée.
**Exceptions.** Contradiction avec un article immuable → révision explicite de la
Constitution (ADR) requise, sinon abandon.
**Doctrines liées.** [[SCC-DOC-0019]], [[SCC-DOC-0015]], [[SCC-DOC-0030]].
**ADR liés.** Requis si la doctrine fait évoluer une politique.
