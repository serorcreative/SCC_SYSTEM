# SCC-DOC-0013 — Documentation avant livraison

| Champ | Valeur |
|-------|--------|
| **Identifiant** | SCC-DOC-0013 |
| **Statut** | Adoptée |
| **Version** | 1.0 |
| **Date** | 2026-07-06 |

## Objectif
Aucune livraison sans documentation complète et à jour.

## Justification
Un composant non documenté est ininterprétable dans cinq ans et non reprenable par
un tiers (humain ou IA). La documentation est une partie du livrable, pas un
supplément optionnel.

## Règle
> Un composant n'est livré qu'avec `README.md` et un dossier `docs/` complets
> (architecture, modèle de données/contrats, extensions), **à jour** vis-à-vis du
> code livré. Un changement de contrat met à jour la doc dans la **même** livraison.

## Exemples
- Chaque moteur V1 livre `README` + `docs/` (architecture, data model, extensions).
- La Fondation documente objets, conventions, interfaces, compatibilité, migration.

## Contre-exemples
- Livrer un module en promettant « la doc plus tard ».
- Modifier un contrat sans mettre à jour `DATA_MODEL.md`.

## Impacts
Reprenabilité, onboarding, confiance. Contrepartie : effort documentaire intégré
au chantier (jamais différé).

## Composants concernés
Tous.

## ADR liés
Aucun à ce jour.

## Documents liés
`SCC_GOVERNANCE.md` §10, `SCC_MODULE_TEMPLATE.md` §4, [[SCC-DOC-0014]].
