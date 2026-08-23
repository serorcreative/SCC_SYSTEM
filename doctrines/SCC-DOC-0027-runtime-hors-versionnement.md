# SCC-DOC-0027 — Runtime hors versionnement

| Champ | Valeur |
|-------|--------|
| **Identifiant** | SCC-DOC-0027 |
| **Statut** | Adoptée |
| **Version** | 1.0 |
| **Date** | 2026-07-06 |

## Objectif
Ne jamais versionner les sorties d'exécution ; ne versionner que le code, la
documentation et la configuration.

## Justification
Les magasins, index, rapports et journaux générés changent à chaque exécution :
les committer pollue l'historique, gonfle les dépôts et brouille les revues. Le
dépôt décrit le **système**, pas ses **exécutions**.

## Règle
> Les sorties runtime (store, index, reports, logs, inférences…) sont **ignorées
> par Git** ; les dossiers runtime sont conservés par un `.gitkeep`. Une livraison
> est un état **propre**, sans artefact d'exécution.

## Exemples
- `.gitignore` de chaque moteur exclut `store/`, `reports/`, `logs/`, `queue/…` ;
  les dossiers restent via `.gitkeep`.
- La revue vérifie « aucune pollution runtime » et nettoie les caches.

## Contre-exemples
- Committer `memory.json`, `index.jsonl` ou un rapport généré.
- Laisser des `__pycache__`/`.pytest_cache` dans une livraison.

## Impacts
Historique propre, dépôts légers, revues claires. Contrepartie : discipline de
`.gitignore` et de nettoyage avant livraison.

## Composants concernés
Tous.

## ADR liés
Aucun à ce jour.

## Documents liés
`SCC_GOVERNANCE.md` §11, `SCC_MODULE_TEMPLATE.md` §6, [[SCC-DOC-0023]].
