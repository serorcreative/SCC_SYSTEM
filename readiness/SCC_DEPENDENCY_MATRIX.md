# SCC — Matrice des dépendances

> Audit `SCC-CORE-READINESS-001`. Emplacement : `01_CCSC/00_SYSTEM/readiness/`.
> Version : 1.0 — 2026-07-06. Vérifications automatiques (imports + contrats).

Cette matrice cartographie les dépendances de SCC — **de construction** (imports de
code) et **de flux de données** (contrats) — et vérifie l'absence de **cycles**.

---

## 1. Dépendances de construction (code)

| Module | Dépend de (code) | Vérifié |
|--------|------------------|---------|
| SCC_FOUNDATION | *(rien)* — bibliothèque standard uniquement | ✅ indépendant |
| SCC_INGESTION | *(rien d'externe)* | ✅ |
| SCC_EXTRACTION | *(rien d'externe)* | ✅ |
| SCC_MEMORY | *(rien d'externe)* | ✅ |
| SCC_KNOWLEDGE | *(rien d'externe)* | ✅ |
| SCC_REASONING | *(rien d'externe)* | ✅ |
| SCC_ORCHESTRATOR | charge dynamiquement les 5 façades (par chemin, pas par paquet) | ✅ couplage contrôlé |

**Résultats mesurés :**
- **Aucun import croisé** entre les cinq moteurs (grep sur `src/`). ✅
- **La Fondation n'importe aucun moteur** (Article 1 de la Constitution respecté). ✅
- **Aucune dépendance externe** (PyPI) dans le socle. ✅

## 2. Dépendances de flux (contrats de données)

Chaîne **linéaire et acyclique** (chaque étape ne consomme que la sortie de la
précédente, en lecture seule) :

```
INGESTION ─index.jsonl→ EXTRACTION ─candidates.jsonl→ MEMORY ─memory.json(validated)→
KNOWLEDGE ─knowledge.json + graph.json→ REASONING ─inferences.jsonl→ (rapports)
```

| Producteur | Contrat produit | Consommateur | Sens |
|------------|-----------------|--------------|------|
| INGESTION | `index.jsonl` | EXTRACTION | → |
| EXTRACTION | `candidates.jsonl` | MEMORY | → |
| MEMORY | `memory.json` (`validated`) | KNOWLEDGE | → |
| KNOWLEDGE | `knowledge.json` + `graph.json` | REASONING | → |
| REASONING | `inferences.jsonl` + rapports | (aval / API / BrainAI) | → |

**Propriété : acyclique.** Aucun contrat ne reboucle vers un producteur amont.

## 3. Dépendances catalogues (couches de spécification)

```
Constitution ▸ Gouvernance ▸ Doctrines ▸ Meta-Model
        │            │           │
        ▼            ▼           ▼
   Capabilities ◀─ Skills ◀─ Workflows ◀─ Agents ◀─ BrainAI
```

- Les couches hautes (Workflows, Agents) **dépendent** des couches basses
  (Skills, Capabilities) — jamais l'inverse.
- **Aucune référence circulaire** entre Skills (vérifié). ✅
- **Aucune référence circulaire** entre Workflows (vérifié — les Workflows se
  référencent en aval, ex. `WF-0004 → WF-0005`, sans boucle). ✅

## 4. Dépendances futures (BrainAI / API / Runtime)

| Composant futur | Dépendra de | Statut du prérequis |
|-----------------|-------------|---------------------|
| **API** (`08_API`) | contrats de sortie (KNOWLEDGE, REASONING) | ✅ contrats stables ; module non construit |
| **Runtime BrainAI** | Orchestrateur + modèle d'Agents + méta-modèle | ⚠️ méta-modèle **conceptuel** (non matérialisé) |
| **BrainAI (inférence LLM)** | interface `Rule` (REASONING) | ✅ point d'extension présent |

## 5. Cycles & anomalies

| Contrôle | Résultat |
|----------|----------|
| Cycle d'imports entre moteurs | ✅ aucun |
| Cycle de flux de données | ✅ aucun (chaîne linéaire) |
| Cycle de références entre Skills | ✅ aucun |
| Dépendance Fondation → moteur | ✅ aucune (interdit respecté) |
| Dépendance externe (PyPI) au socle | ✅ aucune |

**Verdict dépendances : SAIN.** Le graphe de dépendances est **acyclique**, le
découplage par contrats est respecté, et la Fondation est correctement isolée. Aucun
obstacle structurel à la construction du Runtime BrainAI de ce côté.
