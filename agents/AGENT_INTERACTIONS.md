# SCC — Interactions entre Agents

> Modèle des collaborations, décisions, escalades et résolutions de conflits entre
> Agents SCC. Réf. chantier : `SCC-CORE-AGENT-MODEL-001`. Emplacement :
> `01_CCSC/00_SYSTEM/agents/`. Version : 1.0 — 2026-07-06.

Ce document décrit **comment les Agents collaborent**. Il complète les fiches
individuelles ([`AGENTS_INDEX.md`](AGENTS_INDEX.md)) et sert de base à
l'orchestration par le **Superviseur (BrainAI)**.

---

## 1. Principes de collaboration

1. **Séparation des responsabilités** ([[SCC-DOC-0018]]) : chaque Agent a un rôle
   distinct ; les responsabilités ne se chevauchent pas.
2. **Autorité finale humaine** : toute action **T3** (irréversible/sortante) exige une
   validation humaine, quel que soit l'Agent.
3. **Arbitre unique** : l'**Architecte** (A4) tranche les conflits entre Agents ; en
   dernier ressort, l'humain.
4. **Vetos spécialisés** : certains Agents disposent d'un **veto bloquant** sur leur
   domaine (voir §5).
5. **Traçabilité** ([[SCC-DOC-0016]]) : toute décision structurante est consignée
   (ADR) ; toute collaboration laisse une trace.

## 2. Chaînes de décision

### 2.1 Chaîne de construction & livraison (Workflow [[SCC-WF-0004]] / [[SCC-WF-0005]])
```
Produit / Projet  ──(besoin, priorité)──▶  Architecte
Architecte  ──(conception validée)──▶  Développeur
Développeur  ──(code)──▶  Tests  ──(verts)──▶  Documentation
                                   │
        Reviewer + Qualité + Sécurité  ──(revue croisée)──▶  Release Manager
Release Manager  ──(publication, T3)──▶  ★ Validation humaine ★  ──▶  publié
```
- L'**Architecte** valide la conception avant construction.
- **Tests** doit être vert avant revue ; **Documentation** à jour dans la même
  livraison.
- **Reviewer**, **Qualité** et **Sécurité** valident **en parallèle** (validation
  croisée, §4).
- **Release Manager** publie uniquement après revue satisfaite **et** validation
  humaine du push.

### 2.2 Chaîne cognitive (Workflow [[SCC-WF-0001]])
```
Orchestrateur  ▶  Ingestion ▶ Extraction ▶ Mémoire ▶ Connaissance ▶ Raisonnement
                                    │
                         (validation mémoire = acte humain en production)
Superviseur (BrainAI)  ──supervise et compose──▶  ces Agents selon les Workflows
```
- L'**Orchestrateur** enchaîne les Agents cognitifs par contrats de données.
- Le **Superviseur (BrainAI)** compose des Workflows en invoquant les Agents,
  sans outrepasser les vetos ni la règle T3.

### 2.3 Chaîne de gouvernance (Workflows [[SCC-WF-0009]]…[[SCC-WF-0015]])
```
Gouvernance  ──(cadre, doctrines)──▶  tous les Agents
Gardien de la Fondation  ──(garde des contrats)──▶  Développeur / Cognition
Architecte  ──(décision structurante ⇒ ADR)──▶  registre des décisions
```

## 3. Escalades

| Situation | Escalade vers |
|-----------|---------------|
| Décision structurante (contrat, version majeure, nouveau composant) | **Architecte** ⇒ ADR |
| Changement/atteinte à un contrat de données ou de schéma | **Gardien de la Fondation** |
| Risque de sécurité (secret, donnée réelle, faille) | **Sécurité** (veto) |
| Défaut qualité bloquant avant release | **Qualité** (veto) |
| Conflit de priorité / périmètre | **Projet** puis **Produit** |
| Ambiguïté fonctionnelle majeure / conflit non résolu | **Architecte**, puis **humain** |
| Action **T3** (push, public, majeur, moteur gelé, données réelles) | **humain** (obligatoire) |

Règle : un Agent **n'agit jamais au-delà de son autonomie** ; en cas de doute, il
**escalade** plutôt que d'outrepasser.

## 4. Validations croisées

Avant toute livraison (Workflow [[SCC-WF-0016]]), **trois validations indépendantes**
sont requises et concourantes :

- **Reviewer** — architecture, contrats, cohérence, rétrocompatibilité ;
- **Qualité** — tests verts, absence de régression, propreté, conformité ;
- **Sécurité** — aucun secret, aucune donnée réelle, entrées maîtrisées.

Une livraison n'est acceptée que si **les trois** passent. Le **Gardien de la
Fondation** s'ajoute dès qu'un **contrat/schéma** est touché. La décision finale de
publication (T3) appartient à l'**humain**.

## 5. Vetos (autorité bloquante)

| Agent | Veto sur | Effet |
|-------|----------|-------|
| **Sécurité** | tout risque de sécurité | bloque la livraison jusqu'à résolution |
| **Gardien de la Fondation** | rupture d'immuabilité de contrat | bloque tant qu'il n'y a pas d'ADR + version majeure |
| **Qualité** | qualité insuffisante | bloque la release |

Un veto ne se contourne pas : il se **lève** par correction, ou par une **décision
d'architecture explicite** (Architecte + ADR), jamais en silence.

## 6. Conflits possibles & règles de résolution

| Conflit | Résolution |
|---------|-----------|
| **Produit veut une fonctionnalité qui rompt un contrat** | Gardien de la Fondation bloque ⇒ Architecte arbitre ⇒ si retenu, [[SCC-WF-0018]] (majeur + ADR) ; sinon abandon. |
| **Projet veut aller vite, Qualité bloque** | Qualité prime ([[SCC-DOC-0028]] : gate = dette évitée) ; Architecte tranche si nécessaire. |
| **Développeur veut modifier un moteur gelé** | Interdit hors bug critique ([[SCC-WF-0019]]) ou chantier de migration ([[SCC-WF-0008]]) ; sinon consigner dans `FUTURE_REFACTORING.md`. |
| **Deux Agents revendiquent la même responsabilité** | Violation de [[SCC-DOC-0018]] ⇒ Architecte redéfinit les frontières (ADR si besoin). |
| **Superviseur (BrainAI) veut automatiser une action T3** | Interdit : la règle T3 impose l'humain ; le Superviseur prépare, l'humain valide. |
| **Sécurité et Produit s'opposent** | Sécurité a un veto bloquant ; escalade Architecte, mais la sécurité n'est jamais sacrifiée à la vitesse. |

Hiérarchie de résolution (du plus fort au plus faible) :
**Constitution ▸ Gouvernance ▸ Doctrines ▸ arbitrage de l'Architecte ▸ consensus des
Agents**. L'humain reste l'autorité ultime sur toute action T3.

## 7. Cartographie synthétique

```
                         ┌───────────────┐
                         │   Architecte   │  A4 — arbitre final
                         └──────┬────────┘
        ┌───────────────┬───────┼────────┬───────────────┐
   Gouvernance   Gardien Fondation   Produit / Projet   Superviseur (BrainAI)
        │               │(veto contrat)      │                 │ (orchestration)
        ▼               ▼                    ▼                 ▼
   [ Construction ]  [ Cognition ]     [ Assurance & Sécurité ]  [ Exécution ]
   Développeur       Ingestion         Reviewer                  Orchestrateur
   Tests             Extraction        Qualité (veto release)    API
   Documentation     Mémoire           Sécurité (veto bloquant)
                     Connaissance      Release Manager
                     Raisonnement                 │
                                          ★ Validation humaine (T3) ★
```

## 8. Préparation à BrainAI

BrainAI incarnera prioritairement le **Superviseur** (et pourra incarner d'autres
Agents). Il **compose des Workflows** en invoquant les Agents, respecte les
**escalades**, les **vetos** et la **règle T3**, et **trace** chaque décision. Le
présent modèle lui fournit : les rôles, leurs permissions, leurs interactions et
leurs limites — de quoi orchestrer l'écosystème **sans jamais franchir les
garde-fous humains**.
