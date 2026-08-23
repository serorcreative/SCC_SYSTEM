# SCC — Relations officielles

> Partie du métamodèle SCC (M2). Réf. chantier : `SCC-CORE-META-MODEL-001`.
> Version : 1.0 — 2026-07-06. Voir [`META_MODEL.md`](META_MODEL.md) et
> [`ENTITIES.md`](ENTITIES.md).

Seize relations **dirigées** relient les entités SCC. Pour chacune : **définition**,
**sens** (Sujet → Objet), **cardinalité**, **contraintes**, **exemples**. La
**grammaire** (§17) énumère les triplets `(Sujet, relation, Objet)` autorisés.

Notation : `A —relation→ B` se lit « A *relation* B ».

---

## 1. `uses` — utilise
- **Définition** : A mobilise B comme moyen, sans le posséder.
- **Sens** : utilisateur → utilisé.
- **Cardinalité** : N:N.
- **Contraintes** : B doit exister et être compatible ; `uses` ne crée pas de
  dépendance de build (voir `depends_on`).
- **Exemples** : `Skill —uses→ Capability` ; `Workflow —uses→ Skill` ;
  `Agent —uses→ Skill` ; `Runtime —uses→ Engine`.

## 2. `implements` — implémente
- **Définition** : A est une réalisation concrète de B (une abstraction/spec).
- **Sens** : réalisation → abstraction.
- **Cardinalité** : N:N.
- **Contraintes** : B est une spécification (Capability, Contract) ; l'implémentation
  doit respecter le contrat de B.
- **Exemples** : `Engine —implements→ Capability` ;
  `Skill —implements→ Capability` (réalise le « comment ») ;
  `Module —implements→ Contract`.

## 3. `depends_on` — dépend de
- **Définition** : A requiert B pour fonctionner (dépendance dure).
- **Sens** : dépendant → dépendance.
- **Cardinalité** : N:N.
- **Contraintes** : **acyclique** entre Modules ([[SCC-DOC-0003]]) ; la Fondation ne
  dépend d'aucun Module ([[SCC-DOC-0001]]).
- **Exemples** : `Module —depends_on→ Module` (Foundation) ;
  `Engine —depends_on→ Contract` (entrée) ; `Capability —depends_on→ Capability`.

## 4. `orchestrates` — orchestre
- **Définition** : A coordonne l'exécution ordonnée de B.
- **Sens** : orchestrateur → orchestré.
- **Cardinalité** : 1:N.
- **Contraintes** : A détient l'autorité/permission d'exécution ; ne modifie pas B
  ([[SCC-DOC-0003]]).
- **Exemples** : `Runtime —orchestrates→ Engine` ;
  `Workflow —orchestrates→ Skill` ; `BrainAI —orchestrates→ Agent`.

## 5. `consumes` — consomme
- **Définition** : A lit B en entrée.
- **Sens** : consommateur → consommé.
- **Cardinalité** : N:N.
- **Contraintes** : **lecture seule** ([[SCC-DOC-0007]]) ; compatibilité de schéma
  vérifiée à la frontière ([[SCC-DOC-0010]]).
- **Exemples** : `Engine —consumes→ Contract` ; `Agent —consumes→ Data Object` ;
  `API —consumes→ Contract`.

## 6. `produces` — produit
- **Définition** : A génère B en sortie.
- **Sens** : producteur → produit.
- **Cardinalité** : 1:N.
- **Contraintes** : le producteur **possède** ce qu'il écrit ; append-only pour
  provenance/historique ([[SCC-DOC-0006]]).
- **Exemples** : `Engine —produces→ Data Object` ; `Workflow —produces→ Report` ;
  `Engine —produces→ Contract` (instance conforme).

## 7. `validates` — valide
- **Définition** : A contrôle et approuve/refuse B.
- **Sens** : validateur → validé.
- **Cardinalité** : N:N.
- **Contraintes** : A détient l'autorité de validation ; validation **tracée** ;
  action T3 → validation humaine.
- **Exemples** : `Agent —validates→ Module` ; `Agent —validates→ Report` ;
  `Agent —validates→ Data Object` (cycle de vie mémoire).

## 8. `governs` — gouverne
- **Définition** : A énonce des règles opposables sur B.
- **Sens** : gouvernant → gouverné.
- **Cardinalité** : 1:N.
- **Contraintes** : A est normatif (Doctrine, ADR, Agent Gouvernance) ; ne peut
  contredire la Constitution.
- **Exemples** : `Doctrine —governs→ Module` ; `ADR —governs→ Contract` ;
  `Agent(Gouvernance) —governs→ Workflow`.

## 9. `creates` — crée
- **Définition** : A fait exister B.
- **Sens** : créateur → créé.
- **Cardinalité** : 1:N.
- **Contraintes** : le créateur a la permission ; création structurante ⇒ ADR.
- **Exemples** : `Agent —creates→ Module` ; `Workflow —creates→ Module`
  ([[SCC-WF-0004]]) ; `Agent —creates→ Doctrine`.

## 10. `extends` — étend
- **Définition** : A ajoute à B **sans le casser** (additif).
- **Sens** : extension → étendu.
- **Cardinalité** : N:N.
- **Contraintes** : **additif uniquement** ([[SCC-DOC-0004]]) ; aucune rupture (sinon
  `supersedes` + version majeure).
- **Exemples** : `Module —extends→ Module` (évolution) ;
  `Capability —extends→ Capability` ; `Skill —extends→ Skill`.

## 11. `references` — référence
- **Définition** : A pointe vers B (lien souple, informatif).
- **Sens** : référant → référencé.
- **Cardinalité** : N:N.
- **Contraintes** : aucune dépendance fonctionnelle ; relation la plus faible.
- **Exemples** : `Doctrine —references→ Doctrine` ; `Workflow —references→ Skill` ;
  `ADR —references→ Doctrine`.

## 12. `supersedes` — remplace
- **Définition** : A remplace B ; B devient déprécié.
- **Sens** : remplaçant (récent) → remplacé (ancien).
- **Cardinalité** : 1:1 (parfois 1:N).
- **Contraintes** : B est **conservé** (archive, [[SCC-DOC-0030]]) ; jamais de
  suppression ; traçé (souvent par ADR).
- **Exemples** : `ADR —supersedes→ ADR` ; `Module —supersedes→ Module` (version) ;
  `Doctrine —supersedes→ Doctrine`.

## 13. `requires` — requiert
- **Définition** : A a besoin de B comme **précondition** de validité/d'exécution.
- **Sens** : requérant → requis.
- **Cardinalité** : N:N.
- **Contraintes** : précondition **vérifiée à la frontière** avant traitement.
- **Exemples** : `Workflow —requires→ Contract` (artefact d'entrée présent) ;
  `Skill —requires→ Capability` ; `Data Object —requires→ Contract` (schéma
  compatible).

## 14. `incarnates` — incarne *(ajout d'architecte)*
- **Définition** : une intelligence exécute effectivement le rôle d'un Agent.
- **Sens** : intelligence/Runtime → Agent.
- **Cardinalité** : N:N (une IA peut incarner plusieurs Agents ; un Agent peut être
  incarné par plusieurs IA).
- **Contraintes** : l'incarnant hérite du périmètre, des permissions et de
  l'autonomie de l'Agent ; la règle T3 s'applique.
- **Exemples** : `BrainAI —incarnates→ Agent(Superviseur)` ;
  `Claude —incarnates→ Agent(Développeur)`.

## 15. `exposes` — expose *(ajout d'architecte)*
- **Définition** : A rend B accessible à des consommateurs externes.
- **Sens** : exposeur → exposé.
- **Cardinalité** : 1:N.
- **Contraintes** : lecture seule des connaissances ([[SCC-DOC-0007]]) ; contrôle
  d'accès ; aucune donnée sensible ([[SCC-DOC-0023]]).
- **Exemples** : `API —exposes→ Capability` ; `API —exposes→ Contract`.

## 16. `derives_from` — dérive de *(ajout d'architecte — provenance)*
- **Définition** : A tire son existence/contenu de B (lignage).
- **Sens** : dérivé (aval) → source (amont).
- **Cardinalité** : N:N.
- **Contraintes** : **append-only** ([[SCC-DOC-0006]]) ; épine dorsale de la
  traçabilité ([[SCC-DOC-0016]]) ; la confiance se combine le long de la chaîne
  (produit).
- **Exemples** : `Data Object(inférence) —derives_from→ Data Object(connaissance)` ;
  `Data Object(connaissance) —derives_from→ Data Object(mémoire)` → … → source.

---

## 17. Grammaire des triplets autorisés

Un triplet `(Sujet, relation, Objet)` n'est valide que s'il figure ci-dessous.
Toute autre combinaison est **hors grammaire**.

| Sujet | relation | Objet |
|-------|----------|-------|
| Skill | uses | Capability |
| Skill | implements | Capability |
| Skill | requires | Capability |
| Skill | extends | Skill |
| Workflow | uses / orchestrates | Skill |
| Workflow | requires | Contract, Data Object |
| Workflow | produces | Report, Data Object |
| Workflow | creates | Module, Doctrine, ADR, Capability, Skill, Workflow |
| Agent | uses | Skill, Capability |
| Agent | orchestrates | Workflow |
| Agent | validates | Module, Report, Data Object, Contract |
| Agent | creates | Module, Doctrine, ADR, Capability, Skill, Workflow |
| Agent | governs | Module, Workflow, Contract |
| Engine | implements | Capability |
| Engine | consumes | Contract, Data Object |
| Engine | produces | Contract, Data Object, Report |
| Engine | depends_on | Contract |
| Engine | is_a | Module |
| Module | depends_on | Module, Contract |
| Module | implements | Contract |
| Module | extends / supersedes | Module |
| Module | governs (n/a) | — |
| Contract | requires | Contract *(schéma)* |
| Data Object | conforms_to (requires) | Contract |
| Data Object | derives_from | Data Object |
| Report | references | Data Object, Module, Workflow |
| Doctrine | governs | *toute entité* |
| Doctrine | references / supersedes | Doctrine |
| ADR | governs | *toute entité* |
| ADR | supersedes | ADR |
| ADR | references | Doctrine, Capability, Skill, Workflow, Agent, Module, Contract |
| Project | contains (uses) | Module, Workflow, Data Object, Agent |
| API | exposes | Capability, Contract |
| API | consumes | Contract |
| Runtime | orchestrates | Workflow, Agent, Engine |
| Runtime | uses | Engine, Module |
| BrainAI | is_a | Runtime |
| BrainAI | incarnates | Agent |
| BrainAI | orchestrates | Workflow, Agent |
| (Intelligence) | incarnates | Agent |

Notes :
- `is_a` et `conforms_to` sont des relations **de taxonomie** (M2) ; les autres
  sont des relations **d'usage** (M1/M0).
- `governs` par une Doctrine ou un ADR peut viser **n'importe quelle entité** : la
  norme est transverse.
- Toute relation **inverse** est navigable (voir [`GRAPH_MODEL.md`](GRAPH_MODEL.md)) :
  `implements⁻¹` = « est implémenté par », `derives_from⁻¹` = « a pour dérivé ».
