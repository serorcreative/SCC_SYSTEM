# SCC-SKILL-0029 — Vérifier l'intégrité d'un magasin/graphe

| Champ | Valeur |
|-------|--------|
| **Identifiant** | SCC-SKILL-0029 |
| **Famille** | G — Vérifier |
| **Moteur(s) concerné(s)** | SCC_MEMORY, SCC_KNOWLEDGE, SCC_REASONING |
| **Niveau de maturité** | Opérationnel |
| **Version** | 1.0 |

**Objectif.** Contrôler la cohérence interne d'un magasin de mémoire, d'une base de
connaissance ou d'un graphe.

**Description.** Méthode de vérification : empreintes ↔ contenu, provenance présente,
versions valides, relations/liens résolus, avec rapport.

**Capacités utilisées.** [[SCC-CAP-0051]].
**Doctrines concernées.** [[SCC-DOC-0016]], [[SCC-DOC-0014]].
**Prérequis.** Données à vérifier disponibles.
**Entrées.** Un magasin, une base ou un graphe.
**Sorties.** Un rapport d'intégrité (`ok` / problèmes détaillés).

**Procédure générale.**
1. Recalculer et comparer les empreintes.
2. Vérifier provenance, versions et résolution des relations ([[SCC-CAP-0051]]).
3. Agréger en un rapport de vérifications.

**Critères de réussite.** Rapport `ok`, ou anomalies précisément localisées.
**Limites.** Contrôles structurels ; pas de vérification sémantique du contenu.
**Invocation (BrainAI / Agents).** `vérifier_intégrité(cible)` → rapport ; garde-fou
avant toute action de confiance.
**Exemples d'utilisation.** Détecter une empreinte incohérente ou une relation
pendante avant de raisonner.
