# SCC — Modèle de fiche de savoir-faire (Skill)

> Gabarit officiel d'un **Skill SCC**. Réf. chantier : `SCC-CORE-SKILLS-001`.
> Emplacement : `01_CCSC/00_SYSTEM/skills/`. Version : 1.0 — 2026-07-06.

Un **Skill** décrit **COMMENT** SCC réalise un résultat, en **procédure** combinant
une ou plusieurs **capacités** ([`../capabilities/`](../capabilities/)). Là où une
capacité dit *ce que* SCC sait faire, un Skill dit *comment* le faire, pas à pas.
Les Skills sont les **briques d'exécution** de BrainAI, des Workflows et des Agents.

Une fiche = un Skill = un fichier `SCC-SKILL-NNNN-nom-en-kebab.md`.

Copier le bloc ci-dessous pour créer une nouvelle fiche.

---

```markdown
# SCC-SKILL-NNNN — <nom du savoir-faire>

| Champ | Valeur |
|-------|--------|
| **Identifiant** | SCC-SKILL-NNNN |
| **Famille** | <A…I> |
| **Moteur(s) concerné(s)** | <composant(s)> |
| **Niveau de maturité** | Opérationnel / Préparé / Planifié |
| **Version** | 1.0 |

**Objectif.** Le résultat visé, en une phrase.

**Description.** Ce que le Skill accomplit et dans quel contexte — l'angle
« méthode », pas « service ».

**Capacités utilisées.** `[[SCC-CAP-NNNN]]` mobilisées par la procédure.

**Doctrines concernées.** `[[SCC-DOC-NNNN]]` que le Skill respecte.

**Prérequis.** Ce qui doit être vrai avant d'exécuter.

**Entrées.** Ce que le Skill consomme.

**Sorties.** Ce que le Skill produit.

**Procédure générale.** Étapes numérotées, référençant les capacités.

**Critères de réussite.** Comment savoir que le Skill a réussi.

**Limites.** Ce que le Skill ne fait pas ; bornes de la V1.

**Invocation (BrainAI / Agents).** Comment un exécuteur déclenche ce Skill
(intention, paramètres, résultat attendu).

**Exemples d'utilisation.** Un ou deux cas concrets.
```

---

## Conventions de fiche

- **Identifiant** : `SCC-SKILL-NNNN`, séquentiel et global ; jamais réattribué.
- **Famille** : l'une des neuf familles verbales de `SKILLS_INDEX.md`.
- **Niveau de maturité** :
  - `Opérationnel` — la procédure est exercée par les composants V1 ;
  - `Préparé` — contrats et procédure définis, mais pas encore exercés (ex. Skills
    de Fondation/migration) ;
  - `Planifié` — procédure décrite pour une évolution future (ex. automatisation).
- Les renvois utilisent `[[SCC-CAP-NNNN]]` (capacités) et `[[SCC-DOC-NNNN]]` (doctrines).
- Un Skill **décrit une méthode**, pas une implémentation : il survit aux refontes
  internes des moteurs.
