# ADR-0005 — Gouvernance des Agents et règle T3

- **Statut** : Accepté
- **Date** : 2026-07-06
- **Décideur(s)** : Architecte principal SCC
- **Chantier** : SCC-ADR-001 (formalise `SCC-CORE-GOV-001` et `SCC-CORE-AGENT-MODEL-001`)
- **Composants impactés** : modèle d'Agents (`00_SYSTEM/agents`) ; gouvernance ; runtime (application)
- **Doctrines liées** : [[SCC-DOC-0006]], [[SCC-DOC-0007]], [[SCC-DOC-0015]], [[SCC-DOC-0016]] ; Gouvernance §16

## Contexte

SCC devient progressivement autonome : des Agents (rôles) exécutent des workflows,
et le Runtime ordonnance des jobs. Un système capable d'agir doit être **encadré**,
sous peine de réaliser des actions **irréversibles ou sortantes** sans contrôle.

## Problème

Comment autoriser l'autonomie utile tout en garantissant qu'aucune action
critique, irréversible ou tournée vers l'extérieur ne soit exécutée **sans
validation humaine** — et comment rendre cette règle **effective**, pas seulement
déclarative ?

## Décision

SCC adopte une **gouvernance des Agents à deux échelles** et une **règle dure** :

1. **Autonomie A0–A4** (portée par l'acteur/la session) : A0 Observateur · A1
   Assistant · A2 Exécutant supervisé · A3 Autonome de domaine · A4 Autorité.
2. **Confiance T1–T3** (portée par l'action) : T1 Routine · T2 Sensible · T3
   **Critique / irréversible / sortante**.
3. **Règle d'or (dure)** : **toute action T3 exige toujours une validation humaine
   explicite**, quel que soit le niveau d'autonomie — **A4 inclus**. Aucune couche,
   pas même une future intelligence, ne peut lever ce garde-fou ([[ADR-0007]]).
4. **Vetos spécialisés** : des gardiens (Sécurité, Gardien de la Fondation,
   Qualité) peuvent **refuser catégoriquement** une classe d'actions, en priorité
   sur toute autorisation.
5. **Traçabilité intégrale** ([[SCC-DOC-0016]]) : chaque décision de gouvernance
   (autorisation, blocage, refus, approbation) émet un événement d'audit
   **append-only** ([[SCC-DOC-0006]]).

Cette gouvernance est **exécutable** : le Runtime l'applique **dans le chemin de
soumission** des jobs, avant tout ordonnancement — une action T3 non approuvée est
*bloquée*, jamais exécutée silencieusement ([[ADR-0003]], [[SCC-DOC-0015]]).

## Justification

- La distinction **autonomie × confiance** sépare *qui agit* de *quelle gravité a
  l'action* : un acteur très autonome reste bridé sur les actions les plus graves.
- Faire de **T3 une règle dure non contournable** est le cœur de la sûreté : le
  point de bascule irréversible reste **toujours** sous décision humaine.
- Rendre la règle **effective à l'exécution** (et non en simple politique écrite)
  répond au risque, relevé par la revue, qu'un Runtime autonome contourne le
  garde-fou.

## Conséquences

- **Positives** : sûreté par conception ; responsabilité claire ; audit complet ;
  autonomie possible sans perte de contrôle.
- **Négatives / coûts** : friction volontaire sur les actions T3 (attente d'une
  approbation humaine) ; nécessité de classifier correctement la confiance de
  chaque action.
- **Compatibilité / migration** : aucune ; formalise des échelles déjà définies
  dans le modèle d'Agents et appliquées par le Runtime.

## Alternatives étudiées

1. **Autonomie sans plafond** (l'acteur le plus autonome peut tout) — rejeté :
   supprime le garde-fou sur l'irréversible.
2. **Validation humaine sur *toute* action** — rejeté : friction ingérable, tue
   l'autonomie utile ; la granularité T1/T2/T3 cible le juste niveau.
3. **Gouvernance déclarative seule** (politique écrite, non appliquée) — rejeté :
   inefficace face à un exécutant autonome ; la règle doit être *dans* le code du
   chemin d'exécution.
4. **Contrôle a posteriori** (journal + revue après coup) — rejeté : ne prévient
   pas l'action irréversible.

## Impacts

- **Architecture** : garde-fou souverain, supérieur à toute couche cognitive.
- **Runtime** : `RuntimePolicies` matérialise la règle (T3, vetos, plafond
  d'autonomie) de façon déterministe ([[ADR-0003]]).
- **BrainAI** : ne pourra que *conseiller* la gouvernance, jamais la lever
  ([[ADR-0007]]).
- **Risque** : mitige le risque « contournement du garde-fou T3 ».

## Références

- Modèle d'Agents : [`agents/AGENTS_INDEX.md`](../agents/AGENTS_INDEX.md) (échelles
  A0–A4 / T1–T3, règle d'or) ; [`agents/AGENT_TEMPLATE.md`](../agents/AGENT_TEMPLATE.md).
- Gouvernance : [`SCC_GOVERNANCE.md`](../SCC_GOVERNANCE.md) §16.
- Doctrines : [[SCC-DOC-0006]] Append-only · [[SCC-DOC-0007]] Lecture seule ·
  [[SCC-DOC-0015]] Gouvernance avant extension · [[SCC-DOC-0016]] Traçabilité complète.
- Application : `07_RUNTIME/docs/POLICIES.md`.
- ADR liés : [[ADR-0000]], [[ADR-0003]], [[ADR-0007]].
