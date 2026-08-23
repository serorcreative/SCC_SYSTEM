# SCC — Modèle de fiche de workflow

> Gabarit officiel d'un **Workflow SCC**. Réf. chantier : `SCC-CORE-WORKFLOWS-001`.
> Emplacement : `01_CCSC/00_SYSTEM/workflows/`. Version : 1.0 — 2026-07-06.

Un **Workflow** décrit **COMMENT plusieurs Skills s'enchaînent** pour réaliser un
**objectif métier**. C'est une **procédure officielle** — un **plan d'exécution**,
pas du code. Les Workflows sont les plans que **BrainAI** exécutera, en composant
des Skills ([`../skills/`](../skills/)), lesquels mobilisent des capacités
([`../capabilities/`](../capabilities/)).

Hiérarchie : **Capacité** (QUOI) ▸ **Skill** (COMMENT une capacité) ▸ **Workflow**
(COMMENT des Skills s'enchaînent pour un but).

Une fiche = un Workflow = un fichier `SCC-WF-NNNN-nom-en-kebab.md`.

Copier le bloc ci-dessous pour créer une nouvelle fiche.

---

```markdown
# SCC-WF-NNNN — <nom du workflow>

| Champ | Valeur |
|-------|--------|
| **Identifiant** | SCC-WF-NNNN |
| **Domaine** | <famille A…D> |
| **Moteurs SCC concernés** | <composant(s)> |
| **Acteurs concernés** | humain / IA / BrainAI / Agent / orchestrateur |
| **Déclencheur** | ce qui lance le workflow |
| **Niveau de maturité** | Établi / Défini / Planifié |
| **Version** | 1.0 |

**Objectif.** Le but métier, en une phrase.

**Description.** Ce que le workflow accomplit et dans quel contexte.

**Préconditions.** Ce qui doit être vrai avant de démarrer.

**Postconditions.** Ce qui est garanti vrai après réussite.

**Entrées.** Ce que le workflow consomme.

**Sorties.** Ce qu'il produit.

**Skills utilisés.** `[[SCC-SKILL-NNNN]]` enchaînés.

**Capacités utilisées.** `[[SCC-CAP-NNNN]]` mobilisées (via les Skills).

**Étapes détaillées.** Séquence numérotée d'étapes (chacune = un Skill ou une
décision), avec l'acteur responsable.

**Points de contrôle.** Vérifications/validations (dont validations humaines
obligatoires) entre les étapes.

**Critères de réussite.** Comment savoir que l'objectif est atteint.

**Exceptions.** Cas d'échec et conduite à tenir (reprise, arrêt, escalade).

**Doctrines liées.** `[[SCC-DOC-NNNN]]`.

**ADR liés.** ADR encadrant le workflow (le cas échéant).
```

---

## Conventions de fiche

- **Identifiant** : `SCC-WF-NNNN`, séquentiel et global ; jamais réattribué.
- **Domaine** : l'une des quatre familles de `WORKFLOWS_INDEX.md`.
- **Niveau de maturité** :
  - `Établi` — le workflow a déjà été exécuté au moins une fois ;
  - `Défini` — procédure prête, non encore exécutée ;
  - `Planifié` — décrit pour une évolution future.
- **Points de contrôle humains** : un push GitHub, un passage en public, une version
  majeure ou une modification d'un moteur gelé exigent une **validation humaine
  explicite** (jamais automatisée).
- Un Workflow **décrit un plan**, pas une implémentation : il survit aux refontes.
