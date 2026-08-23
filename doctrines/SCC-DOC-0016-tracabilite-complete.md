# SCC-DOC-0016 — Traçabilité complète

| Champ | Valeur |
|-------|--------|
| **Identifiant** | SCC-DOC-0016 |
| **Statut** | Adoptée |
| **Version** | 1.0 |
| **Date** | 2026-07-06 |

## Objectif
Permettre de remonter de n'importe quelle sortie jusqu'à sa source, sans rupture.

## Justification
Un cerveau numérique digne de confiance doit justifier ce qu'il affirme. La
traçabilité — empreintes, provenance, versions, citations — est ce qui distingue
une connaissance fondée d'une assertion arbitraire.

## Règle
> Tout objet porte son identité, sa provenance, sa version et son empreinte. Toute
> conclusion (inférence, réponse) **cite** ses sources. Rien n'est affirmé sans être
> remontable à son origine.

## Exemples
- `REASONING` produit des inférences avec `derivation` (chemin) et `evidence` (ids).
- Les réponses ancrées citent l'entrée de connaissance **et** la provenance mémoire.
- La copie RAW et l'empreinte SHA préservent le lien à la source brute.

## Contre-exemples
- Une réponse sans citation ni chemin justificatif.
- Un objet sans provenance ni empreinte.

## Impacts
Confiance, auditabilité, explicabilité (essentiel pour BrainAI). Contrepartie :
porter systématiquement les métadonnées de traçabilité.

## Composants concernés
Tous ; particulièrement `MEMORY`, `KNOWLEDGE`, `REASONING`.

## ADR liés
Aucun à ce jour.

## Documents liés
`FOUNDATION_PRINCIPLES.md` (Art. 7), [[SCC-DOC-0006]], [[SCC-DOC-0017]].
