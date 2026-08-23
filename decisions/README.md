# SCC — Registre officiel des décisions d'architecture (ADR)

> Chantier : `SCC-ADR-001`. Emplacement : `01_CCSC/00_SYSTEM/decisions/`.
> Version : 1.0 — 2026-07-06. Décideur : Architecte principal SCC.

Ce dossier est le **référentiel officiel des Architecture Decision Records (ADR)**
de Seror Créative Core : la **mémoire des décisions structurantes** du système —
*pourquoi* SCC est ce qu'il est. Il matérialise le prérequis **R-02** de la revue
de préparation et applique la doctrine [[SCC-DOC-0009]] (ADR obligatoire).

- **Format et cycle de vie** des ADR : [`../SCC_DECISION_RECORD.md`](../SCC_DECISION_RECORD.md) (modèle officiel).
- **Immuabilité** : un ADR *Accepté* n'est pas réécrit ; un changement de fond crée
  un nouvel ADR qui **remplace** l'ancien ([[SCC-DOC-0019]]). Un numéro n'est jamais
  réutilisé.
- **Statuts** : Proposé · Accepté · Rejeté · Déprécié · Remplacé par ADR-MMMM.

---

## 1. Index chronologique

| ADR | Titre | Statut | Date | Composants |
|-----|-------|--------|------|------------|
| [ADR-0000](ADR-0000-architecture-generale-scc.md) | Architecture générale de SCC | Accepté | 2026-07-06 | Transverse |
| [ADR-0001](ADR-0001-decouplage-strict-par-contrats.md) | Découplage strict des moteurs par contrats de données | Accepté | 2026-07-06 | Moteurs · orchestrateur · runtime |
| [ADR-0002](ADR-0002-fondation-commune.md) | Fondation commune SCC | Accepté | 2026-07-06 | Fondation · moteurs · runtime |
| [ADR-0003](ADR-0003-runtime-officiel.md) | Runtime officiel SCC | Accepté | 2026-07-06 | `07_RUNTIME` · orchestrateur |
| [ADR-0004](ADR-0004-orchestrateur-transverse.md) | Orchestrateur transverse | Accepté | 2026-07-06 | Orchestrateur · moteurs |
| [ADR-0005](ADR-0005-gouvernance-agents-regle-t3.md) | Gouvernance des Agents et règle T3 | Accepté | 2026-07-06 | Agents · gouvernance · runtime |
| [ADR-0006](ADR-0006-meta-model-officiel.md) | Meta Model officiel | Accepté | 2026-07-06 | Méta-modèle · catalogues |
| [ADR-0007](ADR-0007-readiness-et-criteres-brainai.md) | Readiness et critères d'entrée BrainAI | Accepté | 2026-07-06 | Transverse · BrainAI |

## 2. Index thématique

### Fondations & principes structurants
- [ADR-0000](ADR-0000-architecture-generale-scc.md) — Architecture générale (cadre d'ensemble, adoption du registre ADR).
- [ADR-0001](ADR-0001-decouplage-strict-par-contrats.md) — Découplage par contrats de données.
- [ADR-0002](ADR-0002-fondation-commune.md) — Fondation commune non intrusive.

### Exécution & orchestration
- [ADR-0004](ADR-0004-orchestrateur-transverse.md) — Chaînage transverse des moteurs.
- [ADR-0003](ADR-0003-runtime-officiel.md) — Runtime officiel (couche d'exécution).

### Gouvernance & sûreté
- [ADR-0005](ADR-0005-gouvernance-agents-regle-t3.md) — Autonomie A0–A4, confiance T1–T3, règle dure T3, vetos.

### Modèle du monde & préparation BrainAI
- [ADR-0006](ADR-0006-meta-model-officiel.md) — Méta-modèle officiel (entités/relations).
- [ADR-0007](ADR-0007-readiness-et-criteres-brainai.md) — Verdict de préparation et critères d'entrée BrainAI.

## 3. Carte des dépendances entre ADR

```
ADR-0000  Architecture générale
  ├─▶ ADR-0001  Découplage par contrats
  │     └─▶ ADR-0004  Orchestrateur transverse
  │           └─▶ ADR-0003  Runtime officiel
  ├─▶ ADR-0002  Fondation commune
  │     └─▶ ADR-0003  Runtime officiel
  ├─▶ ADR-0005  Gouvernance & règle T3 ──▶ ADR-0003 (application à l'exécution)
  ├─▶ ADR-0006  Meta Model officiel
  └─▶ ADR-0007  Readiness & critères BrainAI  (s'appuie sur 0003, 0005, 0006)
```

## 4. Couverture des prérequis de préparation

| Prérequis (readiness) | Traité par |
|-----------------------|-----------|
| **R-02** — registre ADR + ADR du Runtime | **Ce chantier** : registre `decisions/` + [ADR-0003](ADR-0003-runtime-officiel.md) |
| **R-01** — matérialiser le graphe du méta-modèle | **Cadré** par [ADR-0006](ADR-0006-meta-model-officiel.md) ; **matérialisation à venir** sous ADR dédié (hors de ce chantier) |

## 5. Décisions officiellement figées

Les huit ADR ci-dessus sont **Acceptés** : ils constituent désormais le référentiel
officiel des décisions d'architecture de SCC. Toute évolution de fond passera par un
**nouvel ADR remplaçant**, jamais par réécriture ([[SCC-DOC-0019]]).

## 6. Convention de numérotation (rappel)

`ADR-NNNN` (quatre chiffres, séquentiel et global). Prochain numéro libre : **ADR-0008**.
Voir [`../SCC_DECISION_RECORD.md`](../SCC_DECISION_RECORD.md) §2.

---

*Registre conforme à [[SCC-DOC-0009]] (ADR obligatoire) et [[SCC-DOC-0019]]
(décisions immuables). Aucun moteur n'a été créé ni modifié par ce chantier.*
