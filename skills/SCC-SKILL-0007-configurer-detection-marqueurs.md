# SCC-SKILL-0007 — Configurer la détection par marqueurs

| Champ | Valeur |
|-------|--------|
| **Identifiant** | SCC-SKILL-0007 |
| **Famille** | B — Extraire |
| **Moteur(s) concerné(s)** | SCC_EXTRACTION |
| **Niveau de maturité** | Opérationnel |
| **Version** | 1.0 |

**Objectif.** Adapter la détection typée à un domaine, sans coder.

**Description.** Méthode de personnalisation des marqueurs par configuration, pour
affiner ce que l'extraction reconnaît.

**Capacités utilisées.** [[SCC-CAP-0012]].
**Doctrines concernées.** [[SCC-DOC-0026]], [[SCC-DOC-0004]].
**Prérequis.** Accès au fichier de configuration d'extraction.
**Entrées.** Des marqueurs/surcharge par type + un seuil de confiance.
**Sorties.** Une configuration d'extraction ajustée.

**Procédure générale.**
1. Identifier les termes caractéristiques du domaine.
2. Renseigner les surcharges de marqueurs et le seuil dans la configuration.
3. Valider par une extraction d'essai sur un échantillon.

**Critères de réussite.** L'extraction reconnaît les éléments visés sans faux
positifs manifestes ; réglage reproductible.
**Limites.** Marqueurs lexicaux (limites de mot) ; pas d'apprentissage en V1.
**Invocation (BrainAI / Agents).** `configurer_extraction(marqueurs, seuil)` →
config appliquée aux extractions suivantes.
**Exemples d'utilisation.** Ajouter des marqueurs métier pour mieux détecter les
« décisions » d'un domaine.
