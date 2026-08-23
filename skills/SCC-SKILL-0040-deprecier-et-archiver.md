# SCC-SKILL-0040 — Déprécier et archiver un élément

| Champ | Valeur |
|-------|--------|
| **Identifiant** | SCC-SKILL-0040 |
| **Famille** | I — Gouverner & Livrer |
| **Moteur(s) concerné(s)** | Transverse (gouvernance) |
| **Niveau de maturité** | Opérationnel |
| **Version** | 1.0 |

**Objectif.** Retirer un élément en douceur, sans jamais le supprimer.

**Description.** Méthode de dépréciation : annonce, période de grâce, retrait en
version majeure, puis archivage — l'élément retiré reste conservé.

**Capacités utilisées.** [[SCC-CAP-0053]].
**Doctrines concernées.** [[SCC-DOC-0030]], [[SCC-DOC-0006]], [[SCC-DOC-0011]].
**Prérequis.** Un élément (composant, document, contrat) à retirer.
**Entrées.** L'élément + l'alternative recommandée.
**Sorties.** Élément déprécié puis archivé sous `99_ARCHIVES/`, avec trace.

**Procédure générale.**
1. Annoncer la dépréciation (doc + ADR), indiquer l'alternative et la version de
   retrait.
2. Maintenir une période de grâce (≥ 1 mineure de coexistence).
3. Retirer en version **majeure** uniquement ; déplacer sous `99_ARCHIVES/` avec date
   et raison.

**Critères de réussite.** Aucune suppression ; retrait planifié et tracé ; archive
conservée.
**Limites.** Suppose le respect du calendrier de versions.
**Invocation (BrainAI / Agents).** `déprécier(élément, alternative)` → cycle de
retrait.
**Exemples d'utilisation.** Retirer un contrat obsolète au profit d'un nouveau.
