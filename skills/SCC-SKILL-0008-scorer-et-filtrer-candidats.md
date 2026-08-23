# SCC-SKILL-0008 — Scorer et filtrer les candidats

| Champ | Valeur |
|-------|--------|
| **Identifiant** | SCC-SKILL-0008 |
| **Famille** | B — Extraire |
| **Moteur(s) concerné(s)** | SCC_EXTRACTION |
| **Niveau de maturité** | Opérationnel |
| **Version** | 1.0 |

**Objectif.** Prioriser les candidats et écarter les moins fiables.

**Description.** Méthode d'attribution d'un score de confiance puis de filtrage par
seuil, pour ne retenir que les candidats exploitables.

**Capacités utilisées.** [[SCC-CAP-0013]].
**Doctrines concernées.** [[SCC-DOC-0016]], [[SCC-DOC-0021]].
**Prérequis.** Candidats extraits.
**Entrées.** Une liste de candidats + un seuil de confiance.
**Sorties.** Candidats scorés, sous-ensemble au-dessus du seuil.

**Procédure générale.**
1. Calculer le score de chaque candidat ([[SCC-CAP-0013]]).
2. Comparer au seuil configuré.
3. Retenir les candidats conformes, journaliser les écartés.

**Critères de réussite.** Scores dans [0, 1] ; candidats sous le seuil écartés et
comptés (pas de coupe silencieuse).
**Limites.** Score heuristique, non appris.
**Invocation (BrainAI / Agents).** `filtrer(candidats, seuil)` → candidats retenus.
**Exemples d'utilisation.** Ne conserver que les candidats de confiance ≥ 0,6.
