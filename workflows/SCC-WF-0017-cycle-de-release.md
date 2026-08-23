# SCC-WF-0017 — Cycle de release

| Champ | Valeur |
|-------|--------|
| **Identifiant** | SCC-WF-0017 |
| **Domaine** | D — Qualité & Release |
| **Moteurs SCC concernés** | le composant à faire mûrir |
| **Acteurs concernés** | architecte principal (humain) + assistant IA |
| **Déclencheur** | promotion d'un composant vers une étape de maturité |
| **Niveau de maturité** | Établi |
| **Version** | 1.0 |

**Objectif.** Faire progresser un composant à travers les étapes de maturité, gate
après gate.

**Description.** Plan de release : Prototype → Alpha → Beta → RC → Stable, chaque
passage conditionné par les critères de `SCC_RELEASE_PROCESS.md`.

**Préconditions.** Composant à une étape donnée ; critères de la gate suivante connus.
**Postconditions.** Composant promu à l'étape supérieure, tagué, consigné au changelog.
**Entrées.** Un composant + sa version courante.
**Sorties.** Une version promue + tag + entrée changelog.

**Skills utilisés.** [[SCC-SKILL-0031]], [[SCC-SKILL-0030]], [[SCC-SKILL-0038]].
**Capacités utilisées.** [[SCC-CAP-0053]], [[SCC-CAP-0052]].

**Étapes détaillées.**
1. Évaluer la gate courante (contrats, tests, doc, revue) selon l'étape visée.
2. Corriger les écarts jusqu'à satisfaire **tous** les critères de la gate.
3. *(humain)* Promouvoir à l'étape suivante ; incrémenter la version en conséquence.
4. Taguer et consigner au changelog (`00_SYSTEM/11_CHANGELOG/`).

**Points de contrôle.** Aucune gate sautée ; contrats gelés dès RC ; **promotion
validée par un humain** ; Stable ⇒ composant gelé.
**Critères de réussite.** Étape atteinte avec tous ses critères ; version et tag
cohérents ; changelog à jour.
**Exceptions.** Nouveau besoin en RC → retour Beta ; défaut bloquant → pas de
promotion.
**Doctrines liées.** [[SCC-DOC-0028]], [[SCC-DOC-0017]], [[SCC-DOC-0010]].
**ADR liés.** Requis pour un engagement structurant à Stable.
