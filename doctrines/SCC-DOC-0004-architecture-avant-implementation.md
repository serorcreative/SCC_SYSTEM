# SCC-DOC-0004 — Architecture avant implémentation

| Champ | Valeur |
|-------|--------|
| **Identifiant** | SCC-DOC-0004 |
| **Statut** | Adoptée |
| **Version** | 1.0 |
| **Date** | 2026-07-06 |

## Objectif
Arrêter le périmètre, les entrées/sorties et les contrats **avant** d'écrire le
code.

## Justification
Concevoir d'abord évite les impasses, les réécritures et les contrats instables.
Chaque module SCC a été précédé d'un périmètre figé (rôle, entrée, sortie,
contrat) validé avant construction.

## Règle
> Avant d'implémenter un composant, on définit et fige : son rôle unique, son
> entrée, sa sortie, son contrat de données et ses points d'extension. La
> conception précède la construction.

## Exemples
- Les périmètres de `KNOWLEDGE` et `REASONING` ont été formalisés (rôle, entrées,
  responsabilités, sorties, non-périmètre) avant tout code.

## Contre-exemples
- Commencer à coder un moteur sans savoir ce qu'il consomme ni ce qu'il produit.
- Découvrir le contrat de sortie « en chemin » et le changer après coup.

## Impacts
Moins de réécriture, contrats stables dès le départ. Contrepartie : un temps de
conception incompressible en amont.

## Composants concernés
Tous les futurs modules.

## ADR liés
Aucun à ce jour.

## Documents liés
`SCC_MODULE_TEMPLATE.md`, `SCC_RELEASE_PROCESS.md` (gate Prototype → Alpha).
