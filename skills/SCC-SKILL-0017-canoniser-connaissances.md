# SCC-SKILL-0017 — Canoniser des connaissances compatibles

| Champ | Valeur |
|-------|--------|
| **Identifiant** | SCC-SKILL-0017 |
| **Famille** | D — Consolider |
| **Moteur(s) concerné(s)** | SCC_KNOWLEDGE |
| **Niveau de maturité** | Opérationnel |
| **Version** | 1.0 |

**Objectif.** Réunir des objets de même domaine et sujet en une connaissance unique.

**Description.** Méthode de canonisation : détection de la clé canonique (domaine +
sujet), fusion cumulant provenance, tags, confiance max et versions.

**Capacités utilisées.** [[SCC-CAP-0025]], [[SCC-CAP-0014]], [[SCC-CAP-0017]],
[[SCC-CAP-0019]].
**Doctrines concernées.** [[SCC-DOC-0005]], [[SCC-DOC-0006]], [[SCC-DOC-0016]].
**Prérequis.** Objets mémoire validés partageant une clé canonique.
**Entrées.** Des objets validés compatibles.
**Sorties.** Une entrée de connaissance canonique.

**Procédure générale.**
1. Calculer la clé canonique (domaine + sujet normalisé).
2. Créer l'entrée si absente, sinon fusionner ([[SCC-CAP-0025]]).
3. Cumuler provenance, tags, confiance max ; versionner si le contenu change.

**Critères de réussite.** Une entrée unique par sujet canonique ; toutes les sources
tracées.
**Limites.** Clé canonique = domaine + sujet (titre sinon contenu).
**Invocation (BrainAI / Agents).** intégré à `consolider` ; explicitable pour un
sujet donné.
**Exemples d'utilisation.** Fusionner plusieurs expressions d'une même doctrine.
