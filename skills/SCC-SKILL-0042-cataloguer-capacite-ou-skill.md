# SCC-SKILL-0042 — Cataloguer une capacité ou un skill

| Champ | Valeur |
|-------|--------|
| **Identifiant** | SCC-SKILL-0042 |
| **Famille** | I — Gouverner & Livrer |
| **Moteur(s) concerné(s)** | Transverse (gouvernance) |
| **Niveau de maturité** | Opérationnel |
| **Version** | 1.0 |

**Objectif.** Maintenir à jour les catalogues de capacités et de savoir-faire.

**Description.** Méthode d'ajout d'une capacité (fiche `SCC-CAP-NNNN`) ou d'un
skill au catalogue officiel, avec numérotation et index — pour préparer
l'exploitation par BrainAI.

**Capacités utilisées.** [[SCC-CAP-0053]].
**Doctrines concernées.** [[SCC-DOC-0030]], [[SCC-DOC-0015]], [[SCC-DOC-0016]].
**Prérequis.** Une capacité ou un savoir-faire à documenter.
**Entrées.** La description de la capacité/du skill.
**Sorties.** Une fiche `SCC-CAP-NNNN` ou `SCC-SKILL-NNNN` + mise à jour de l'index.

**Procédure générale.**
1. Attribuer le prochain identifiant libre (jamais réattribué).
2. Renseigner le gabarit correspondant (`CAPABILITY_TEMPLATE.md` ou `SKILL_TEMPLATE.md`).
3. Relier aux capacités/doctrines/moteurs ; mettre à jour l'index et la répartition.

**Critères de réussite.** Fiche complète, liée et cohérente ; index à jour ; liens
résolus.
**Limites.** Documentaire ; ne crée pas la capacité, la décrit.
**Invocation (BrainAI / Agents).** `cataloguer(type, description)` → fiche + index.
**Exemples d'utilisation.** Ajouter une capacité de recherche vectorielle quand elle
sera introduite.
