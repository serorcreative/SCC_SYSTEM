# SCC — Modèle officiel de module

> Réf. chantier : `SCC-CORE-GOV-001`. Emplacement : `01_CCSC/00_SYSTEM/`.
> Version : 1.0 — 2026-07-06. À suivre pour **tout futur module SCC**.

Ce modèle décrit la forme canonique d'un composant SCC. Il reflète la structure
éprouvée par les composants V1. **Tout nouveau module s'y conforme** ; toute
déviation justifiée fait l'objet d'un ADR.

---

## 1. Structure des dossiers

```
<MODULE>/                         # dépôt Git dédié (SCC_<NOM>)
├── pyproject.toml                # paquet scc_<nom>, src-layout, pytest, sans dépendance
├── README.md                     # intention, usage, arborescence, liens docs
├── .gitignore                    # ignore runtime, caches, secrets, .DS_Store
├── config/                       # configuration JSON (chemins, paramètres)
│   └── <module>.json
├── docs/                         # documentation détaillée
│   ├── ARCHITECTURE.md
│   ├── DATA_MODEL.md             # objets d'entrée/sortie (contrats)
│   └── EXTENSIONS.md             # points d'extension
├── src/scc_<nom>/                # le paquet (src-layout)
│   ├── __init__.py               # __version__, exports publics
│   ├── __main__.py               # python -m scc_<nom>
│   ├── cli.py                    # interface ligne de commande (argparse)
│   ├── engine.py                 # façade programmatique
│   ├── core/                     # modèles, config, rapport, erreurs, (horloge), loader
│   └── <domaines>/               # sous-paquets par responsabilité
├── tests/                        # pytest : unitaires + intégration + CLI
│   ├── conftest.py               # fixtures isolées, horloge déterministe
│   └── test_*.py
└── <runtime>/                    # dossiers de sortie (store/, reports/, logs/…)
    └── .gitkeep                  # conservés, contenu ignoré par Git
```

## 2. Conventions

- **Nommage** : dépôt `SCC_<NOM>`, paquet `scc_<nom>`, CLI `scc-<nom>`.
- **Identifiants, timestamps, confiance, statuts, relations, erreurs, rapports** :
  conformes à la Fondation (voir `foundation/docs/CONVENTIONS.md`).
- **Python** moderne, compatible `>=3.9`, `from __future__ import annotations`.
- **Docstrings** en français ; code et identifiants en conventions techniques.
- **Zéro dépendance externe** dans le socle ; briques lourdes optionnelles isolées.

## 3. Architecture

- **Couplage par contrat de données** : le module consomme la sortie d'un autre via
  un `from_dict` **tolérant**, sans importer son code.
- **Une responsabilité par module** ; sous-paquets par domaine ; testables isolément.
- **Façade** (`engine.py`) + **CLI** (`cli.py`) comme points d'entrée.
- **Injectabilité** : horloge et fabrique d'identifiants injectées (tests
  déterministes).
- **Extensibilité** : points d'extension via interfaces/registres, jamais par
  modification du cœur.
- **Cible de long terme** : produire/consommer des `SccObject` et estampiller
  `schema_version` (voir `foundation/docs/MIGRATION.md`).

## 4. Documentation

Obligatoire : `README.md` + `docs/ARCHITECTURE.md` + `docs/DATA_MODEL.md`
(+ `EXTENSIONS.md` si points d'extension). La doc décrit **entrée, sortie,
contrat, architecture, extensions**. Elle est **mise à jour dans la même livraison**
que le code qu'elle décrit.

## 5. Tests

- **pytest**, `src` sur `pythonpath` (`pyproject`), `testpaths = ["tests"]`.
- Unitaires (chaque brique) + intégration (bout en bout) + CLI (`version`, commande
  principale).
- **Déterministes** (horloge/id injectés), **isolés** (répertoires temporaires).
- **Tous verts** ; **aucune régression** ; **aucune pollution** des dossiers du dépôt.

## 6. Git

1. `git init -b main` dans le dossier du module.
2. `.gitignore` en place (runtime, caches, secrets exclus ; `.gitkeep` conservés).
3. Revue des fichiers stagés : **uniquement code/docs/config** (aucun binaire,
   secret, donnée réelle ou sortie runtime).
4. Commit conventionnel (`feat(<nom>): …`) avec le *trailer* `Co-Authored-By` requis.

## 7. GitHub

- `gh repo create serorcreative/SCC_<NOM> --private --source . --push`.
- Description claire en une phrase. Dépôt **privé** par défaut.
- Vérifier l'état distant : branche `main`, visibilité `PRIVATE`, `main → origin/main`.

## 8. Rapport final (livraison)

À la fin d'un chantier de module, présenter un rapport unique :

- rapport final (synthèse) ;
- architecture obtenue ;
- nouveaux modules ;
- objets/contrats définis ;
- résultats des tests ;
- état Git/GitHub (dépôt, commit, visibilité) ;
- remarques d'architecture ;
- entrées ajoutées à `FUTURE_REFACTORING.md` le cas échéant.

## 9. Checklist de livraison

- [ ] Structure de dossiers conforme (§1).
- [ ] Nommage `SCC_<NOM>` / `scc_<nom>` / `scc-<nom>` respecté.
- [ ] Conventions Fondation respectées (identifiants, temps, confiance, statuts…).
- [ ] Couplage par contrat de données uniquement (aucun import croisé de moteur).
- [ ] Zéro dépendance externe (ou dépendances lourdes isolées et documentées).
- [ ] `README` + `docs/` complets et à jour.
- [ ] Tests unitaires + intégration + CLI, **tous verts**, déterministes, isolés.
- [ ] Aucune régression ; aucune pollution runtime ; caches nettoyés.
- [ ] Aucun secret, aucune donnée réelle, aucun export utilisateur committé.
- [ ] `.gitignore` correct ; `.gitkeep` pour les dossiers runtime.
- [ ] Commit conventionnel + `Co-Authored-By`.
- [ ] Dépôt GitHub **privé** créé et poussé ; état distant vérifié.
- [ ] Revue [`SCC_REVIEW_CHECKLIST.md`](SCC_REVIEW_CHECKLIST.md) satisfaite.
- [ ] ADR créé si décision structurante.
- [ ] Rapport final présenté.

---

*Ce modèle est la garantie qu'un module écrit dans cinq ans ressemblera à ceux
d'aujourd'hui — condition d'un écosystème cohérent et reprenable.*
