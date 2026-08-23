# SCC-WF-0012 — Création d'une Capability

| Champ | Valeur |
|-------|--------|
| **Identifiant** | SCC-WF-0012 |
| **Domaine** | C — Gouvernance & Décision |
| **Moteurs SCC concernés** | aucun (référentiel `00_SYSTEM/capabilities`) |
| **Acteurs concernés** | architecte (humain) + assistant IA |
| **Déclencheur** | une capacité (service) à documenter au catalogue |
| **Niveau de maturité** | Établi |
| **Version** | 1.0 |

**Objectif.** Cataloguer une capacité (CE QUE SCC sait faire) de façon stable.

**Description.** Plan d'ajout d'une fiche de capacité au catalogue, classée en famille.

**Préconditions.** Le service existe ou est spécifié ; famille identifiée.
**Postconditions.** Capacité `SCC-CAP-NNNN` cataloguée et indexée.
**Entrées.** La description du service.
**Sorties.** Une fiche de capacité + index à jour.

**Skills utilisés.** [[SCC-SKILL-0042]].
**Capacités utilisées.** [[SCC-CAP-0053]].

**Étapes détaillées.**
1. Attribuer le prochain `SCC-CAP-NNNN` libre.
2. Renseigner `CAPABILITY_TEMPLATE.md` (objectif, entrées/sorties, contrats, statut
   `Disponible`/`Latente`, limitations, doctrines).
3. Classer dans l'une des huit familles ; mettre à jour l'index et la répartition.
4. Vérifier les liens.

**Points de contrôle.** Granularité « service » ; statut honnête
(`Disponible`/`Latente`) ; liens résolus.
**Critères de réussite.** Fiche complète, classée, indexée, cohérente.
**Exceptions.** Chevauchement avec une capacité existante → fusionner ou préciser la
frontière.
**Doctrines liées.** [[SCC-DOC-0030]], [[SCC-DOC-0015]], [[SCC-DOC-0016]].
**ADR liés.** Requis si la famille de classification change.
