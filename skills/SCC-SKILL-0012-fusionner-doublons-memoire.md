# SCC-SKILL-0012 — Fusionner des doublons en mémoire

| Champ | Valeur |
|-------|--------|
| **Identifiant** | SCC-SKILL-0012 |
| **Famille** | C — Mémoriser |
| **Moteur(s) concerné(s)** | SCC_MEMORY |
| **Niveau de maturité** | Opérationnel |
| **Version** | 1.0 |

**Objectif.** Réunir plusieurs sources d'un même fait en un objet unique tracé.

**Description.** Méthode de fusion appliquée lorsqu'un candidat partage la clé de
déduplication d'un objet : enrichissement de provenance, union des tags, confiance
maximale.

**Capacités utilisées.** [[SCC-CAP-0016]], [[SCC-CAP-0019]], [[SCC-CAP-0014]].
**Doctrines concernées.** [[SCC-DOC-0005]], [[SCC-DOC-0006]].
**Prérequis.** Objet cible identifié par clé.
**Entrées.** Un candidat + un objet compatible.
**Sorties.** L'objet enrichi (une seule instance conservée).

**Procédure générale.**
1. Confirmer la compatibilité (clé de déduplication commune).
2. Ajouter la provenance, unir les tags, retenir la confiance max ([[SCC-CAP-0016]]).
3. Versionner si le contenu change ; persister.

**Critères de réussite.** Un seul objet subsiste ; toutes les origines tracées ;
confiance = maximum.
**Limites.** Fusion sur clé exacte (proximité gérée en amont par [[SCC-SKILL-0009]]).
**Invocation (BrainAI / Agents).** implicite lors de `mémoriser` ; explicitable via
`fusionner(candidat, objet)`.
**Exemples d'utilisation.** Consolider deux notes décrivant la même décision.
