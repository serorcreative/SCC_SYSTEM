# SCC — Index des savoir-faire (Skills)

> Catalogue officiel des **savoir-faire** de Seror Créative Core — **COMMENT** SCC
> réalise ses capacités. Réf. chantier : `SCC-CORE-SKILLS-001`. Emplacement :
> `01_CCSC/00_SYSTEM/skills/`. Version de l'index : 1.0 — 2026-07-06.

**Capacité vs Skill.** Une **capacité** ([`../capabilities/`](../capabilities/))
décrit *ce que* SCC sait faire (un service). Un **Skill** décrit *comment* SCC le
fait (une **procédure** combinant des capacités). Les Skills sont les **briques
d'exécution** invoquées par **BrainAI**, les **Workflows** et les **Agents**.

Chaque Skill possède une fiche autonome (`SCC-SKILL-NNNN`), au format de
[`SKILL_TEMPLATE.md`](SKILL_TEMPLATE.md), incluant une **procédure générale** et
une note d'**invocation** pour les exécuteurs.

---

## Classification par familles (verbes d'exécution — orientées BrainAI)

Les Skills sont classés par **verbe d'action**, car BrainAI les invoque comme des
**actions**. À chaque famille correspond un verbe cognitif.

| Famille | Verbe | Rôle |
|--------|-------|------|
| **A — Ingérer** | acquérir | faire entrer et fiabiliser des sources |
| **B — Extraire** | dériver | tirer des éléments cognitifs typés |
| **C — Mémoriser** | retenir | persister, valider, entretenir la mémoire |
| **D — Consolider** | savoir | bâtir la connaissance et son graphe |
| **E — Raisonner** | inférer | répondre, déduire, analyser, prioriser |
| **F — Orchestrer** | exécuter | enchaîner et rejouer les traitements |
| **G — Vérifier** | garantir | contrôler, rapporter, réviser, nettoyer |
| **H — Fonder & Migrer** | unifier | exploiter la Fondation, migrer en douceur |
| **I — Gouverner & Livrer** | encadrer | livrer, décider, déprécier, cataloguer |

**Maturité** : `Opérationnel` (exercé en V1) · `Préparé` (procédure prête, non
encore exercée) · `Planifié` (pour une évolution future).

---

## Répertoire complet

### A — Ingérer
| ID | Skill | Maturité |
|----|-------|----------|
| [SCC-SKILL-0001](SCC-SKILL-0001-ingerer-source-unique.md) | Ingérer une source unique | Opérationnel |
| [SCC-SKILL-0002](SCC-SKILL-0002-ingerer-repertoire.md) | Ingérer un répertoire (lot) | Opérationnel |
| [SCC-SKILL-0003](SCC-SKILL-0003-decompresser-et-ingerer-archive.md) | Décompresser et ingérer une archive | Opérationnel |
| [SCC-SKILL-0004](SCC-SKILL-0004-detecter-et-ingerer-nouveautes.md) | Détecter et ingérer les nouveautés | Préparé |
| [SCC-SKILL-0005](SCC-SKILL-0005-cataloguer-actif-non-textuel.md) | Cataloguer un actif non textuel | Opérationnel |

### B — Extraire
| ID | Skill | Maturité |
|----|-------|----------|
| [SCC-SKILL-0006](SCC-SKILL-0006-extraire-elements-cognitifs.md) | Extraire les éléments cognitifs d'un corpus | Opérationnel |
| [SCC-SKILL-0007](SCC-SKILL-0007-configurer-detection-marqueurs.md) | Configurer la détection par marqueurs | Opérationnel |
| [SCC-SKILL-0008](SCC-SKILL-0008-scorer-et-filtrer-candidats.md) | Scorer et filtrer les candidats | Opérationnel |
| [SCC-SKILL-0009](SCC-SKILL-0009-dedupliquer-candidats.md) | Dédupliquer un lot de candidats | Opérationnel |

### C — Mémoriser
| ID | Skill | Maturité |
|----|-------|----------|
| [SCC-SKILL-0010](SCC-SKILL-0010-memoriser-lot-candidats.md) | Mémoriser un lot de candidats | Opérationnel |
| [SCC-SKILL-0011](SCC-SKILL-0011-valider-rejeter-archiver.md) | Valider / rejeter / archiver un objet | Opérationnel |
| [SCC-SKILL-0012](SCC-SKILL-0012-fusionner-doublons-memoire.md) | Fusionner des doublons en mémoire | Opérationnel |
| [SCC-SKILL-0013](SCC-SKILL-0013-reviser-et-versionner.md) | Réviser et versionner un objet | Opérationnel |
| [SCC-SKILL-0014](SCC-SKILL-0014-lier-deux-objets.md) | Lier deux objets | Opérationnel |
| [SCC-SKILL-0015](SCC-SKILL-0015-interroger-memoire.md) | Interroger la mémoire | Opérationnel |

### D — Consolider
| ID | Skill | Maturité |
|----|-------|----------|
| [SCC-SKILL-0016](SCC-SKILL-0016-consolider-memoire-en-connaissance.md) | Consolider la mémoire validée en connaissance | Opérationnel |
| [SCC-SKILL-0017](SCC-SKILL-0017-canoniser-connaissances.md) | Canoniser des connaissances compatibles | Opérationnel |
| [SCC-SKILL-0018](SCC-SKILL-0018-construire-vue-semantique.md) | Construire la vue sémantique | Opérationnel |
| [SCC-SKILL-0019](SCC-SKILL-0019-controler-coherence-connaissance.md) | Contrôler la cohérence de la connaissance | Opérationnel |
| [SCC-SKILL-0020](SCC-SKILL-0020-interroger-connaissance.md) | Interroger la connaissance | Opérationnel |

### E — Raisonner
| ID | Skill | Maturité |
|----|-------|----------|
| [SCC-SKILL-0021](SCC-SKILL-0021-repondre-avec-citations.md) | Répondre avec citations | Opérationnel |
| [SCC-SKILL-0022](SCC-SKILL-0022-inferer-faits.md) | Inférer de nouveaux faits | Opérationnel |
| [SCC-SKILL-0023](SCC-SKILL-0023-assembler-contexte.md) | Assembler un contexte | Opérationnel |
| [SCC-SKILL-0024](SCC-SKILL-0024-auditer-savoir.md) | Auditer le savoir (lacunes & contradictions) | Opérationnel |
| [SCC-SKILL-0025](SCC-SKILL-0025-prioriser-connaissances.md) | Prioriser les connaissances | Opérationnel |

### F — Orchestrer
| ID | Skill | Maturité |
|----|-------|----------|
| [SCC-SKILL-0026](SCC-SKILL-0026-executer-tour-de-cerveau.md) | Exécuter un tour de cerveau complet | Opérationnel |
| [SCC-SKILL-0027](SCC-SKILL-0027-rejouer-etape-depuis-artefact.md) | Rejouer une étape depuis un artefact | Préparé |
| [SCC-SKILL-0028](SCC-SKILL-0028-isoler-execution.md) | Isoler une exécution | Opérationnel |

### G — Vérifier
| ID | Skill | Maturité |
|----|-------|----------|
| [SCC-SKILL-0029](SCC-SKILL-0029-verifier-integrite.md) | Vérifier l'intégrité d'un magasin/graphe | Opérationnel |
| [SCC-SKILL-0030](SCC-SKILL-0030-produire-rapport-etat.md) | Produire un rapport d'état | Opérationnel |
| [SCC-SKILL-0031](SCC-SKILL-0031-passer-revue-livraison.md) | Passer la revue de livraison | Opérationnel |
| [SCC-SKILL-0032](SCC-SKILL-0032-nettoyer-avant-livraison.md) | Nettoyer avant livraison | Opérationnel |

### H — Fonder & Migrer
| ID | Skill | Maturité |
|----|-------|----------|
| [SCC-SKILL-0033](SCC-SKILL-0033-envelopper-objet-existant.md) | Envelopper un objet existant (from_legacy) | Préparé |
| [SCC-SKILL-0034](SCC-SKILL-0034-verifier-compatibilite-schema.md) | Vérifier la compatibilité de schéma | Préparé |
| [SCC-SKILL-0035](SCC-SKILL-0035-migrer-primitive-partagee.md) | Migrer une primitive partagée vers la Fondation | Planifié |
| [SCC-SKILL-0036](SCC-SKILL-0036-etendre-vocabulaire-registre.md) | Étendre un vocabulaire via le registre | Préparé |
| [SCC-SKILL-0037](SCC-SKILL-0037-rendre-conforme-protocol.md) | Rendre un composant conforme à un Protocol | Préparé |

### I — Gouverner & Livrer
| ID | Skill | Maturité |
|----|-------|----------|
| [SCC-SKILL-0038](SCC-SKILL-0038-livrer-nouveau-module.md) | Livrer un nouveau module | Opérationnel |
| [SCC-SKILL-0039](SCC-SKILL-0039-rediger-adr.md) | Rédiger un ADR | Opérationnel |
| [SCC-SKILL-0040](SCC-SKILL-0040-deprecier-et-archiver.md) | Déprécier et archiver un élément | Opérationnel |
| [SCC-SKILL-0041](SCC-SKILL-0041-formaliser-doctrine.md) | Formaliser une doctrine | Opérationnel |
| [SCC-SKILL-0042](SCC-SKILL-0042-cataloguer-capacite-ou-skill.md) | Cataloguer une capacité ou un skill | Opérationnel |

**Total : 42 Skills** — 35 `Opérationnel`, 6 `Préparé`, 1 `Planifié`.

---

## Répartition

| Famille | Nombre |
|--------|--------|
| A — Ingérer | 5 |
| B — Extraire | 4 |
| C — Mémoriser | 6 |
| D — Consolider | 5 |
| E — Raisonner | 5 |
| F — Orchestrer | 3 |
| G — Vérifier | 4 |
| H — Fonder & Migrer | 5 |
| I — Gouverner & Livrer | 5 |

## Préparation à BrainAI

Chaque Skill est décrit comme une **action invocable** : une intention, des
paramètres, une procédure et des critères de réussite. BrainAI (et les Agents)
composeront des **Workflows** en enchaînant des Skills — par exemple : *Ingérer →
Extraire → Mémoriser → Consolider → Raisonner* est la composition réalisée par le
Skill [SCC-SKILL-0026](SCC-SKILL-0026-executer-tour-de-cerveau.md).

Les Skills restent **agnostiques de l'exécuteur** : ils décrivent la méthode, que
l'appelant soit un humain, l'orchestrateur, un Agent ou BrainAI.

## Gouvernance du catalogue

- Un Skill reçoit le **prochain identifiant libre** ; un numéro n'est jamais
  réattribué.
- Un Skill **décrit une méthode**, pas une implémentation : il survit aux refontes.
- L'ajout d'un Skill structurant est tracé par un **ADR**
  ([`../SCC_DECISION_RECORD.md`](../SCC_DECISION_RECORD.md)).
- Respecte les doctrines, en premier lieu [[SCC-DOC-0016]] (traçabilité),
  [[SCC-DOC-0004]] (méthode avant exécution) et [[SCC-DOC-0029]] (exécution branchable).
