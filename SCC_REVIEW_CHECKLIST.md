# SCC — Checklist officielle de revue

> Réf. chantier : `SCC-CORE-GOV-001`. Emplacement : `01_CCSC/00_SYSTEM/`.
> Version : 1.0 — 2026-07-06. À appliquer avant toute livraison (voir
> [`SCC_GOVERNANCE.md`](SCC_GOVERNANCE.md) §16).

Cette checklist est la **condition de validation** d'une livraison. Chaque item est
soit satisfait, soit justifié par un ADR. Une case non cochable sans justification
**bloque** la livraison.

Convention : ✅ conforme · ⚠️ à surveiller (non bloquant, à consigner) · ❌ bloquant.

---

## 1. Architecture

- [ ] Une responsabilité claire par module ; sous-paquets cohérents.
- [ ] Façade (`engine.py`) et CLI (`cli.py`) présentes et fonctionnelles.
- [ ] Points d'extension via interfaces/registres, pas par modification du cœur.
- [ ] Injectabilité (horloge, identifiants) respectée.
- [ ] Aucun couplage caché ; aucune dépendance circulaire.

## 2. Foundation

- [ ] Conventions Fondation respectées (identifiants, timestamps UTC, confiance
      [0,1], statuts, relations, rapports, erreurs).
- [ ] Pas de réinvention d'une brique déjà offerte par la Fondation (sinon : entrée
      dans `FUTURE_REFACTORING.md`).
- [ ] Si production/consommation de `SccObject` : `schema_version` estampillée.
- [ ] Aucune dépendance de la Fondation vers un moteur (Article 1 de la Constitution).

## 3. Contrats de données

- [ ] Entrées/sorties documentées dans `docs/DATA_MODEL.md`.
- [ ] `from_dict` **tolérants** (champs absents comblés, inconnus ignorés).
- [ ] Aucun import croisé entre moteurs ; échange par fichiers uniquement.
- [ ] Format de sortie stable et rétrocompatible (ou rupture versionnée + ADR).

## 4. Documentation

- [ ] `README.md` : intention, usage, arborescence, liens docs.
- [ ] `docs/` complet (architecture, modèle de données, extensions).
- [ ] Documentation **à jour** vis-à-vis du code livré (même livraison).
- [ ] Rapport final de livraison présent.

## 5. Sécurité

- [ ] Aucun secret committé (clé, jeton, identifiant).
- [ ] Aucune donnée réelle ni export utilisateur (OpenAI…) — fixtures uniquement.
- [ ] Entrées externes traitées avec prudence (ex. anti « zip slip »).
- [ ] Moindre privilège pour les accès (GitHub, services).

## 6. Qualité

- [ ] Zéro dépendance externe dans le socle (ou dépendances lourdes isolées).
- [ ] Code modulaire, lisible, idiomatique, cohérent avec l'existant.
- [ ] Aucune duplication évitable (mutualisation privilégiée).
- [ ] Python `>=3.9` ; `from __future__ import annotations`.
- [ ] Caches nettoyés ; aucune pollution des dossiers du dépôt.

## 7. Performances

- [ ] Complexité raisonnable sur les volumes visés (pas d'O(n²) caché sur gros lots
      sans justification).
- [ ] Lecture par flux pour les gros fichiers (pas de chargement intégral inutile).
- [ ] Empreintes/index calculés une fois, réutilisés.
- [ ] Limites et troncatures éventuelles **journalisées** (pas de coupe silencieuse).

## 8. Compatibilité

- [ ] `schema_version` présente sur les documents échangés.
- [ ] Compatibilité vérifiée à la frontière (même majeur, mineur ≥ requis).
- [ ] Les évolutions sont **additives** (aucun retrait/renommage hors majeur).

## 9. Rétrocompatibilité

- [ ] Les consommateurs existants continuent de fonctionner sans changement.
- [ ] Aucune rupture de contrat non versionnée.
- [ ] Dépréciations annoncées avec période de grâce et alternative (gouvernance §9).
- [ ] Aucun moteur gelé modifié (hors bug critique documenté).

## 10. Conformité

- [ ] Structure conforme à [`SCC_MODULE_TEMPLATE.md`](SCC_MODULE_TEMPLATE.md).
- [ ] Étape de maturité conforme à [`SCC_RELEASE_PROCESS.md`](SCC_RELEASE_PROCESS.md).
- [ ] Politiques de [`SCC_GOVERNANCE.md`](SCC_GOVERNANCE.md) respectées.
- [ ] Décisions structurantes tracées par ADR ([`SCC_DECISION_RECORD.md`](SCC_DECISION_RECORD.md)).
- [ ] Tests : unitaires + intégration + CLI, **tous verts**, déterministes, isolés.

---

## Verdict de revue

| Axe | Verdict | Note |
|-----|---------|------|
| Architecture | | |
| Foundation | | |
| Contrats | | |
| Documentation | | |
| Sécurité | | |
| Qualité | | |
| Performances | | |
| Compatibilité | | |
| Rétrocompatibilité | | |
| Conformité | | |

**Décision** : ⬜ Livraison acceptée · ⬜ À corriger · ⬜ Refusée.
Revue par : ____________ — Date : __________.

> Une revue n'est pas une formalité : c'est le dernier rempart avant que la dette
> n'entre dans l'écosystème.
