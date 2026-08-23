# SCC — Modèle de fiche d'Agent

> Gabarit officiel d'un **Agent SCC**. Réf. chantier : `SCC-CORE-AGENT-MODEL-001`.
> Emplacement : `01_CCSC/00_SYSTEM/agents/`. Version : 1.0 — 2026-07-06.

Un **Agent** est un **rôle fonctionnel**, non une IA particulière. Claude, ChatGPT,
BrainAI ou une IA future peuvent **incarner** un ou plusieurs Agents. Un Agent
exerce des **compétences** ([Skills](../skills/)) et des **capacités**
([Capabilities](../capabilities/)) pour exécuter des **workflows**
([Workflows](../workflows/)), dans un **périmètre** et sous des **permissions**
définis, à un **niveau d'autonomie** donné.

Une fiche = un Agent = un fichier `SCC-AGENT-NNNN-nom-en-kebab.md`.

Copier le bloc ci-dessous pour créer une nouvelle fiche.

---

```markdown
# SCC-AGENT-NNNN — <nom de l'agent>

| Champ | Valeur |
|-------|--------|
| **Identifiant** | SCC-AGENT-NNNN |
| **Famille** | <1…5> |
| **Niveau d'autonomie** | A0 / A1 / A2 / A3 / A4 |
| **Niveau de confiance requis** | T1 / T2 / T3 (plafond des actions autonomes) |
| **Moteurs SCC concernés** | <composant(s)> |
| **Version** | 1.0 |

**Mission.** La raison d'être de l'Agent, en une phrase.

**Responsabilités.** Ce dont l'Agent répond.

**Périmètre d'action.** Ce sur quoi il agit ; et ce qui est hors périmètre.

**Permissions.** Actions autorisées (lire / écrire / exécuter / valider / publier)
sur quelles ressources (docs, code, tests, catalogues, contrats, dépôts, moteurs).

**Limites.** Ce que l'Agent ne fait jamais.

**Compétences (Skills).** `[[SCC-SKILL-NNNN]]` maîtrisés.

**Capacités (Capabilities).** `[[SCC-CAP-NNNN]]` mobilisées.

**Workflows exécutables.** `[[SCC-WF-NNNN]]` que l'Agent peut conduire.

**Doctrines applicables.** `[[SCC-DOC-NNNN]]`.

**ADR liés.** Le cas échéant.

**Interactions avec les autres Agents.** Qui il sollicite, qui le sollicite,
validations croisées.

**Conditions d'escalade.** Quand et vers qui il escalade.

**Exemples d'utilisation.** Un ou deux cas concrets.
```

---

## Échelles de référence (partagées)

### Niveaux d'autonomie
| Niveau | Nom | Description |
|--------|-----|-------------|
| **A0** | Observateur | lit et rend compte ; n'agit pas. |
| **A1** | Assistant | propose ; agit seulement après approbation. |
| **A2** | Exécutant supervisé | agit dans son périmètre ; toute action **T3** exige un point de contrôle humain. |
| **A3** | Autonome de domaine | agit et décide dans son domaine ; escalade les décisions structurantes. |
| **A4** | Autorité | valide, arbitre, tranche (réservé à l'Architecte / à l'humain). |

### Niveaux de confiance (par action)
| Niveau | Nom | Exemples | Qui peut agir seul |
|--------|-----|----------|--------------------|
| **T1** | Routine | lire, produire un rapport, écrire un document de travail | A2+ |
| **T2** | Sensible | commit local, modifier un catalogue, changer un contrat interne | A3+ (et avis du Gardien de la Fondation si contrat) |
| **T3** | Critique / irréversible / sortante | push, création de dépôt, passage public, version majeure, modification d'un moteur gelé, action sur données réelles | **jamais seul — validation humaine obligatoire** |

**Règle d'or.** Le niveau d'autonomie **plafonne** le niveau de confiance qu'un
Agent peut engager seul. Une action **T3** requiert **toujours** une validation
humaine (doctrine de sécurité et de gouvernance), quel que soit l'Agent.

- **Incarnation-agnostique** : un Agent décrit un rôle ; l'IA qui l'incarne (Claude,
  ChatGPT, BrainAI…) hérite de son périmètre, de ses permissions et de son autonomie.
