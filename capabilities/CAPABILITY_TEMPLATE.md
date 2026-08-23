# SCC — Modèle de fiche de capacité

> Gabarit officiel d'une **capacité SCC**. Réf. chantier : `SCC-CORE-CAPABILITIES-001`.
> Emplacement : `01_CCSC/00_SYSTEM/capabilities/`. Version : 1.0 — 2026-07-06.

Une **capacité** décrit *ce que SCC sait faire*, **indépendamment de son
implémentation**. Elle est destinée à être consommée par BrainAI, les Workflows,
les Agents et les applications. Une fiche = une capacité = un fichier
`SCC-CAP-NNNN-nom-en-kebab.md`.

Copier le bloc ci-dessous pour créer une nouvelle fiche.

---

```markdown
# SCC-CAP-NNNN — <nom de la capacité>

| Champ | Valeur |
|-------|--------|
| **Identifiant** | SCC-CAP-NNNN |
| **Catégorie** | <famille A…H> |
| **Moteur(s) concerné(s)** | <composant(s) porteur(s)> |
| **Niveau de maturité** | Prototype / Alpha / Beta / RC / Stable |
| **Statut** | Disponible / Latente / Dépréciée |
| **Version** | 1.0 |

**Objectif.** Ce que la capacité permet d'accomplir, en une phrase.

**Description.** Que fait la capacité, comment elle se comporte, ce qui la
caractérise — sans détail d'implémentation.

**Entrées.** Ce qu'elle consomme (nature, format).

**Sorties.** Ce qu'elle produit (nature, format).

**Contrats de données utilisés.** Fichiers/objets de contrat en jeu (ex.
`index.jsonl`, `SccObject`, `knowledge.json`).

**Prérequis.** Conditions nécessaires avant usage.

**Dépendances.** Autres capacités ou composants requis.

**Limitations.** Ce que la capacité **ne fait pas** ; bornes connues de la V1.

**Composants consommateurs.** Qui l'utilise (aujourd'hui et cible : BrainAI,
Workflows, Agents, applications).

**Doctrines liées.** `[[SCC-DOC-NNNN]]` pertinentes.

**ADR liés.** ADR justifiant ou encadrant la capacité (le cas échéant).

**Exemples d'utilisation.** Un ou deux cas concrets.
```

---

## Conventions de fiche

- **Identifiant** : `SCC-CAP-NNNN`, séquentiel et global ; jamais réattribué.
- **Catégorie** : l'une des huit familles de `CAPABILITIES_INDEX.md`.
- **Maturité** : échelle de `SCC_RELEASE_PROCESS.md`.
- **Statut** :
  - `Disponible` — la capacité est effectivement exercée par un composant V1 ;
  - `Latente` — le contrat existe (Fondation) mais n'est pas encore branché aux
    moteurs (adoption prévue par migration) ;
  - `Dépréciée` — en voie de retrait (gouvernance §9).
- Les renvois de doctrine utilisent `[[SCC-DOC-NNNN]]`.
- Une capacité **décrit un service**, pas une fonction : elle reste stable même si
  l'implémentation change.
