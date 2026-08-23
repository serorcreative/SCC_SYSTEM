# SCC — Architecture Decision Records (ADR)

> Réf. chantier : `SCC-CORE-GOV-001`. Emplacement : `01_CCSC/00_SYSTEM/`.
> Version : 1.0 — 2026-07-06. Modèle officiel des décisions d'architecture SCC.

Un **ADR** consigne une **décision d'architecture** : son contexte, les options
étudiées, le choix retenu et ses conséquences. Les ADR forment la **mémoire des
décisions** de SCC : ils expliquent *pourquoi* le système est ce qu'il est, bien
après que les personnes aient oublié. Toute décision structurante **doit** produire
un ADR (voir [`SCC_GOVERNANCE.md`](SCC_GOVERNANCE.md) §16).

Une décision est « structurante » si elle : rompt un contrat, crée une version
majeure, introduit/retire un composant, change une convention, rend un dépôt public,
ou touche durablement l'architecture.

---

## 1. Format

Chaque ADR est un fichier Markdown suivant ce gabarit :

```markdown
# ADR-NNNN — <titre court à l'impératif>

- **Statut** : Proposé | Accepté | Rejeté | Déprécié | Remplacé par ADR-MMMM
- **Date** : AAAA-MM-JJ
- **Décideur(s)** : <rôle/personne>
- **Chantier** : <réf. chantier, ex. SCC-CORE-GOV-001>
- **Composants impactés** : <liste>
- **Doctrines liées** : <articles Constitution / politiques gouvernance>

## Contexte
Le problème, les forces en présence, les contraintes.

## Options envisagées
1. Option A — description, avantages, inconvénients.
2. Option B — …
3. Option C — …

## Décision
L'option retenue, formulée clairement et sans ambiguïté.

## Conséquences
- Positives : …
- Négatives / coûts : …
- Impacts sur la compatibilité et la migration : …
- Suivi éventuel : entrées `FUTURE_REFACTORING.md`, ADR à venir.

## Références
Liens vers documents, contrats, ADR liés.
```

## 2. Numérotation

- Identifiant : `ADR-NNNN`, entier **à quatre chiffres**, **séquentiel et global**
  à l'écosystème (`ADR-0001`, `ADR-0002`, …).
- Un numéro attribué n'est **jamais réutilisé**, même si l'ADR est rejeté.
- Nom de fichier : `ADR-NNNN-titre-en-kebab-case.md`.
- `ADR-0000` est réservé au **méta-ADR** décrivant l'adoption du processus ADR.

## 3. Cycle de vie

```
Proposé ──▶ Accepté ──▶ (Déprécié | Remplacé par ADR-MMMM)
   │
   └──▶ Rejeté
```

| Statut | Signification |
|--------|---------------|
| **Proposé** | rédigé, en discussion, non encore tranché. |
| **Accepté** | décision en vigueur ; fait autorité. |
| **Rejeté** | option écartée ; conservé pour mémoire (le numéro reste pris). |
| **Déprécié** | encore valide mais en voie de retrait ; alternative indiquée. |
| **Remplacé** | supplanté par un ADR plus récent (référence croisée obligatoire). |

Un ADR **Accepté** n'est jamais réécrit sur le fond : on ne le modifie pas, on en
crée un nouveau qui le **remplace** (traçabilité des décisions).

## 4. Versionnement

- Le **contenu décisionnel** d'un ADR Accepté est **immuable**. Seules les
  corrections éditoriales mineures (typo, lien mort) sont permises, datées en pied.
- Un changement de fond = **nouvel ADR** remplaçant le précédent (`Remplacé par
  ADR-MMMM`), et non une nouvelle version du même fichier.
- Le statut est la seule métadonnée d'en-tête qui évolue dans le temps.

## 5. Archivage

- Les ADR vivent dans `01_CCSC/00_SYSTEM/decisions/` (un fichier par ADR).
- Un ADR **Rejeté**, **Déprécié** ou **Remplacé** **reste en place** (jamais
  supprimé) : sa valeur est mémorielle. Son statut d'en-tête suffit à le signaler.
- Les artefacts volumineux associés à une décision retirée peuvent être déplacés
  sous `00_SYSTEM/99_ARCHIVES/`, l'ADR conservant le lien.

## 6. Référencement

- Un **index** `decisions/README.md` liste tous les ADR : numéro, titre, statut,
  date, composants — tenu à jour à chaque ajout.
- Les documents de gouvernance et la carte d'architecture **citent** les ADR
  pertinents (ex. « rupture de contrat justifiée par `ADR-0007` »).
- Un ADR référence toujours ses ADR liés (précédent/remplacé/associés).
- Les commits/chantiers introduisant une décision structurante citent l'ADR
  correspondant.

## 7. Liens avec les doctrines SCC

Tout ADR indique explicitement les **doctrines** qu'il applique, précise ou fait
évoluer :

- **Constitution** ([`FOUNDATION_PRINCIPLES.md`](FOUNDATION_PRINCIPLES.md)) : un ADR
  ne peut **contredire** un article immuable ; il ne peut que l'**appliquer** ou
  déclencher sa **révision explicite** (elle-même actée par ADR).
- **Gouvernance** ([`SCC_GOVERNANCE.md`](SCC_GOVERNANCE.md)) : un ADR peut préciser
  ou faire évoluer une politique ; la modification de la gouvernance renvoie à l'ADR.
- **Compatibilité** : tout ADR emportant une rupture précise la nouvelle
  `SCHEMA_VERSION` et la stratégie de migration.

---

## Exemple — gabarit prêt à copier

```markdown
# ADR-0000 — Adopter le processus ADR pour SCC

- **Statut** : Accepté
- **Date** : 2026-07-06
- **Décideur(s)** : Architecte principal SCC
- **Chantier** : SCC-CORE-GOV-001
- **Composants impactés** : gouvernance (transverse)
- **Doctrines liées** : Constitution Art. 9 ; Gouvernance §16

## Contexte
SCC accumule des décisions structurantes (contrats, versions, découplage) sans
trace formelle. Le risque : oublier le « pourquoi » et défaire des choix fondés.

## Options envisagées
1. Aucune trace formelle — simple, mais perte de mémoire garantie.
2. Notes libres dans les README — dispersées, non normées.
3. ADR numérotés et centralisés — norme éprouvée, traçable.

## Décision
Adopter des ADR numérotés (`ADR-NNNN`), centralisés dans `00_SYSTEM/decisions/`,
selon le présent modèle.

## Conséquences
- Positives : mémoire des décisions, cohérence pluriannuelle, onboarding facilité.
- Coûts : rédiger un ADR par décision structurante.
- Migration : aucune ; s'applique aux décisions à venir.

## Références
`SCC_GOVERNANCE.md`, `FOUNDATION_PRINCIPLES.md`.
```

> Un ADR coûte quinze minutes aujourd'hui et épargne des jours dans cinq ans.
> C'est le meilleur ratio de toute la gouvernance.
