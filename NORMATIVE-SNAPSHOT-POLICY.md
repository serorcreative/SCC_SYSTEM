# Politique du snapshot normatif 00_SYSTEM (L0-B)

**But.** Démontrer ultérieurement **exactement quel corpus normatif gouvernait le
système** au début de la réunification canonique (lot L0). Dépôt local, **sans
remote, non poussé** pendant L0.

## VERSIONNÉ (corpus normatif, non génératif au sens métier)
- Documents racine de gouvernance :
  `FOUNDATION_PRINCIPLES.md`, `SCC_GOVERNANCE.md`, `SCC_ARCHITECTURE_MAP.md`,
  `SCC_DECISION_RECORD.md`, `SCC_MODULE_TEMPLATE.md`, `SCC_RELEASE_PROCESS.md`,
  `SCC_REVIEW_CHECKLIST.md`, `FUTURE_REFACTORING.md`
- `doctrines/` · `decisions/` (ADR) · `capabilities/` · `skills/` · `agents/` ·
  `workflows/` · `readiness/` · `meta_model/` · `graph/`

Note sur `graph/` : les fichiers `SCC_GRAPH_*` sont **dérivés du meta_model** mais
sont versionnés **délibérément** ici — ils font partie de l'état normatif qui
gouvernait le système au moment du snapshot (baseline probante).

## EXCLU (voir .gitignore)
- **Dépôts imbriqués** `foundation/`, `orchestrator/` → référencés par commit
  dans `NESTED-REPOS.md` (jamais absorbés, `.git` intacts).
- **Secrets** `03_SECRETS/`, `04_CERTIFICATES/`, `05_KEYS/` → jamais versionnés.
- **Scaffolds d'infrastructure non-normatifs** `00_CONFIGURATION/`,
  `01_ENVIRONMENTS/`, `02_SETTINGS/`, `06_USERS/`, `07_PERMISSIONS/`,
  `08_SERVICES/`, `09_DEPLOYMENT/`, `10_VERSIONING/`, `11_CHANGELOG/`,
  `99_ARCHIVES/` → hors périmètre du corpus normatif (décor, cf. RS-023).
- **Caches / dérivés système** : `__pycache__/`, `*.pyc`, `.pytest_cache/`, `.DS_Store`.

## Méthode d'ajout
`git add` **ciblé** sur les chemins ci-dessus uniquement — **jamais** `git add .`
aveugle (interdiction L0-B). Aucune suppression, aucun déplacement, aucun renommage.

## Rollback
`rm -rf 00_SYSTEM/.git` + suppression de `.gitignore`, `NESTED-REPOS.md`,
`NORMATIVE-SNAPSHOT-POLICY.md`. Les fichiers du corpus et les `.git` imbriqués
restent inchangés.
