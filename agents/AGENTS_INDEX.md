# SCC — Index des Agents

> Modèle officiel des **Agents** de Seror Créative Core — des **rôles fonctionnels**,
> non des IA particulières. Réf. chantier : `SCC-CORE-AGENT-MODEL-001`. Emplacement :
> `01_CCSC/00_SYSTEM/agents/`. Version de l'index : 1.0 — 2026-07-06.

Un Agent **incarne un rôle** : Claude, ChatGPT, **BrainAI** ou une IA future peut
en incarner un ou plusieurs. Chaque Agent exerce des [Skills](../skills/) et
[capacités](../capabilities/) pour conduire des [Workflows](../workflows/), dans un
périmètre et sous des permissions définis. **Ce modèle est la base directe du futur
BrainAI**, qui orchestrera les Agents.

Chaque Agent possède une fiche autonome (`SCC-AGENT-NNNN`), au format de
[`AGENT_TEMPLATE.md`](AGENT_TEMPLATE.md). Les échelles d'**autonomie (A0–A4)** et de
**confiance (T1–T3)** sont définies dans le template et rappelées ci-dessous.

---

## Échelles (rappel)

- **Autonomie** : A0 Observateur · A1 Assistant · A2 Exécutant supervisé ·
  A3 Autonome de domaine · A4 Autorité.
- **Confiance** : T1 Routine · T2 Sensible · T3 Critique/irréversible/sortante.
- **Règle d'or** : une action **T3 exige toujours une validation humaine**, quel que
  soit l'Agent.

## Classification par familles

| Famille | Domaine | Finalité |
|--------|---------|----------|
| **1 — Direction & Gouvernance** | orienter et encadrer | vision, conformité, contrats, priorités |
| **2 — Cognition (moteurs)** | faire fonctionner le cerveau | ingérer, extraire, mémoriser, savoir, raisonner |
| **3 — Construction** | bâtir | développer, tester, documenter |
| **4 — Assurance & Sécurité** | garantir | revue, qualité, sécurité, release |
| **5 — Exécution & Interface** | exécuter et exposer | orchestrer, exposer, superviser |

---

## Répertoire complet

### 1 — Direction & Gouvernance
| ID | Agent | Autonomie | Confiance |
|----|-------|-----------|-----------|
| [SCC-AGENT-0001](SCC-AGENT-0001-architecte.md) | Architecte | A4 | T2 (T3 avec humain) |
| [SCC-AGENT-0002](SCC-AGENT-0002-gouvernance.md) | Gouvernance | A3 | T2 |
| [SCC-AGENT-0003](SCC-AGENT-0003-gardien-fondation.md) | Gardien de la Fondation | A3 | T2 |
| [SCC-AGENT-0004](SCC-AGENT-0004-produit.md) | Produit | A2 | T1 |
| [SCC-AGENT-0005](SCC-AGENT-0005-projet.md) | Projet | A2 | T1 |

### 2 — Cognition (moteurs SCC)
| ID | Agent | Autonomie | Confiance |
|----|-------|-----------|-----------|
| [SCC-AGENT-0006](SCC-AGENT-0006-ingestion.md) | Ingestion | A3 | T2 |
| [SCC-AGENT-0007](SCC-AGENT-0007-extraction.md) | Extraction | A3 | T2 |
| [SCC-AGENT-0008](SCC-AGENT-0008-memoire.md) | Mémoire | A3 | T2 |
| [SCC-AGENT-0009](SCC-AGENT-0009-connaissance.md) | Connaissance | A3 | T2 |
| [SCC-AGENT-0010](SCC-AGENT-0010-raisonnement.md) | Raisonnement | A3 | T2 |

### 3 — Construction
| ID | Agent | Autonomie | Confiance |
|----|-------|-----------|-----------|
| [SCC-AGENT-0011](SCC-AGENT-0011-developpeur.md) | Développeur | A2 | T2 |
| [SCC-AGENT-0012](SCC-AGENT-0012-tests.md) | Tests | A3 | T1 |
| [SCC-AGENT-0013](SCC-AGENT-0013-documentation.md) | Documentation | A3 | T1 |

### 4 — Assurance & Sécurité
| ID | Agent | Autonomie | Confiance |
|----|-------|-----------|-----------|
| [SCC-AGENT-0014](SCC-AGENT-0014-reviewer.md) | Reviewer | A3 | T1 |
| [SCC-AGENT-0015](SCC-AGENT-0015-qualite.md) | Qualité | A3 | T1 (veto release) |
| [SCC-AGENT-0016](SCC-AGENT-0016-securite.md) | Sécurité | A3 | T1 (veto bloquant) |
| [SCC-AGENT-0017](SCC-AGENT-0017-release-manager.md) | Release Manager | A2 | T2 (T3 avec humain) |

### 5 — Exécution & Interface
| ID | Agent | Autonomie | Confiance |
|----|-------|-----------|-----------|
| [SCC-AGENT-0018](SCC-AGENT-0018-orchestrateur.md) | Orchestrateur | A3 | T2 |
| [SCC-AGENT-0019](SCC-AGENT-0019-api.md) | API | A2 | T2 |
| [SCC-AGENT-0020](SCC-AGENT-0020-superviseur-brainai.md) | Superviseur (BrainAI) | A3 | T2 (T3 avec humain) |

**Total : 20 Agents**, répartis en 5 familles.

---

## Répartition

| Famille | Nombre |
|--------|--------|
| 1 — Direction & Gouvernance | 5 |
| 2 — Cognition (moteurs) | 5 |
| 3 — Construction | 3 |
| 4 — Assurance & Sécurité | 4 |
| 5 — Exécution & Interface | 3 |

## Principes du modèle d'Agents

- **Rôle ≠ IA** : un Agent est un rôle ; l'IA qui l'incarne hérite de son périmètre,
  de ses permissions et de son autonomie.
- **Autorité finale humaine** : toute action **T3** requiert une validation humaine.
- **Vetos spécialisés** : **Sécurité** (veto bloquant sur risque), **Gardien de la
  Fondation** (veto sur immuabilité des contrats), **Qualité** (veto release).
- **Arbitre** : l'**Architecte** (A4) tranche les conflits entre Agents ; en dernier
  ressort, l'humain.
- **Cerveau d'orchestration** : le **Superviseur (BrainAI)** compose et supervise les
  Agents en suivant les Workflows, sans jamais outrepasser les vetos ni la règle T3.

Les collaborations, chaînes de décision, escalades, validations croisées, conflits
et règles de résolution sont détaillés dans
[`AGENT_INTERACTIONS.md`](AGENT_INTERACTIONS.md).

## Gouvernance du catalogue

- Un Agent reçoit le **prochain identifiant libre** ; un numéro n'est jamais
  réattribué.
- L'ajout d'un Agent ou la modification d'une autonomie/permission structurante est
  tracé par un **ADR** ([`../SCC_DECISION_RECORD.md`](../SCC_DECISION_RECORD.md)).
- Respecte les doctrines, en premier lieu [[SCC-DOC-0018]] (séparation des
  responsabilités), [[SCC-DOC-0016]] (traçabilité) et [[SCC-DOC-0023]] (sécurité).
