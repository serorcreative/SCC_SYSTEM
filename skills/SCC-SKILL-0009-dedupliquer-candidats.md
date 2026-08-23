# SCC-SKILL-0009 — Dédupliquer un lot de candidats

| Champ | Valeur |
|-------|--------|
| **Identifiant** | SCC-SKILL-0009 |
| **Famille** | B — Extraire |
| **Moteur(s) concerné(s)** | SCC_EXTRACTION |
| **Niveau de maturité** | Opérationnel |
| **Version** | 1.0 |

**Objectif.** Réduire un lot de candidats aux éléments distincts, en gardant le
meilleur.

**Description.** Méthode de déduplication exacte puis approchée (Jaccard), conservant
le représentant de plus forte confiance.

**Capacités utilisées.** [[SCC-CAP-0014]].
**Doctrines concernées.** [[SCC-DOC-0005]], [[SCC-DOC-0016]].
**Prérequis.** Candidats scorés.
**Entrées.** Une liste de candidats + un seuil de similarité.
**Sorties.** Une liste dédupliquée + un décompte de doublons retirés.

**Procédure générale.**
1. Calculer la clé de déduplication (type + contenu normalisé).
2. Collapser les doublons exacts, puis les proches (Jaccard ≥ seuil) ([[SCC-CAP-0014]]).
3. Conserver le représentant de plus forte confiance.

**Critères de réussite.** Aucun doublon exact restant ; décompte des retraits fourni.
**Limites.** Similarité lexicale (Jaccard) ; paraphrase profonde non détectée en V1.
**Invocation (BrainAI / Agents).** `dédupliquer(candidats, seuil)` → candidats
uniques.
**Exemples d'utilisation.** Fusionner deux formulations quasi identiques d'une même
décision.
