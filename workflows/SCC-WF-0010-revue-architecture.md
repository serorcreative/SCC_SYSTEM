# SCC-WF-0010 — Revue d'architecture

| Champ | Valeur |
|-------|--------|
| **Identifiant** | SCC-WF-0010 |
| **Domaine** | C — Gouvernance & Décision |
| **Moteurs SCC concernés** | le composant/chantier revu |
| **Acteurs concernés** | architecte principal (humain) + assistant IA |
| **Déclencheur** | proposition de conception ou de changement structurant |
| **Niveau de maturité** | Établi |
| **Version** | 1.0 |

**Objectif.** Vérifier qu'une conception respecte l'architecture SCC avant de la
construire.

**Description.** Plan de revue de conception : confronter une proposition aux
principes (Constitution, doctrines, contrats), arbitrer, décider.

**Préconditions.** Une proposition de conception formulée (périmètre, contrats).
**Postconditions.** Conception validée, à corriger, ou refusée — décision tracée.
**Entrées.** Une proposition d'architecture/conception.
**Sorties.** Un verdict de revue + éventuels ADR.

**Skills utilisés.** [[SCC-SKILL-0031]], [[SCC-SKILL-0039]].
**Capacités utilisées.** [[SCC-CAP-0053]].

**Étapes détaillées.**
1. Vérifier la conformité aux doctrines et à la Constitution (couplage, contrats,
   responsabilités, Fondation).
2. Confronter aux contrats de données et à la compatibilité.
3. Identifier les décisions structurantes ⇒ ADR ([[SCC-SKILL-0039]]).
4. Rendre le verdict (valider / corriger / refuser).

**Points de contrôle.** Aucune violation de la Constitution ; contrats stables ou
rupture versionnée + ADR ; responsabilités non chevauchantes.
**Critères de réussite.** Conception conforme et décidée ; décisions structurantes
tracées.
**Exceptions.** Conflit avec un article immuable → refus, ou révision explicite de la
Constitution (ADR) ; ambiguïté majeure → escalade humaine.
**Doctrines liées.** [[SCC-DOC-0004]], [[SCC-DOC-0015]], [[SCC-DOC-0018]], [[SCC-DOC-0003]].
**ADR liés.** Créés au besoin.
