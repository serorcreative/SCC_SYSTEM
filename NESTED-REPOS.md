# Dépôts imbriqués de 00_SYSTEM — référence par commit (L0-B)

Ce dépôt de corpus normatif **n'absorbe pas** les dépôts Git imbriqués : il les
**référence** par chemin + commit. Leurs `.git` restent intacts et souverains.
Toute reconstruction ultérieure devra les traiter comme des dépôts distincts.

| Dépôt imbriqué | Chemin | Branche | Commit référencé |
|---|---|---|---|
| SCC_FOUNDATION | `foundation/` | main | `f38539340b9f5cbf489b5c9b9b8a449eb3a04e40` |
| SCC_ORCHESTRATOR | `orchestrator/` | main | `8f4eff71b7aaf8b7f61f716abf2f404e4d40b4a3` |

> Source de vérité de la topologie complète des 19 dépôts :
> `17_BRAINAI_BOOTSTRAP/registry/baseline/repos.json` (L0-A).
