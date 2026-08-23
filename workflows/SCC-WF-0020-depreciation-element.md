# SCC-WF-0020 — Dépréciation d'un élément

| Champ | Valeur |
|-------|--------|
| **Identifiant** | SCC-WF-0020 |
| **Domaine** | D — Qualité & Release |
| **Moteurs SCC concernés** | le composant/contrat/document concerné |
| **Acteurs concernés** | architecte principal (humain) + assistant IA |
| **Déclencheur** | un élément devenu obsolète ou remplacé |
| **Niveau de maturité** | Défini |
| **Version** | 1.0 |

**Objectif.** Retirer un élément en douceur, sans jamais le supprimer.

**Description.** Plan de dépréciation : annonce, période de grâce, retrait en version
majeure, archivage — l'élément retiré est conservé.

**Préconditions.** Alternative recommandée disponible.
**Postconditions.** Élément déprécié puis archivé sous `99_ARCHIVES/`, avec trace.
**Entrées.** L'élément à retirer + son remplaçant.
**Sorties.** Élément archivé + ADR + changelog.

**Skills utilisés.** [[SCC-SKILL-0040]], [[SCC-SKILL-0039]].
**Capacités utilisées.** [[SCC-CAP-0053]].

**Étapes détaillées.**
1. Annoncer la dépréciation (doc + **ADR**), indiquer l'alternative et la version de
   retrait.
2. Maintenir une **période de grâce** (≥ 1 mineure de coexistence).
3. Retirer en version **majeure** uniquement ; déplacer sous `99_ARCHIVES/` avec date
   et raison.
4. Mettre à jour index/changelog ; conserver les liens.

**Points de contrôle.** **Aucune suppression** ; retrait planifié en majeur ; archive
conservée ; alternative fournie.
**Critères de réussite.** Élément déprécié, période de grâce respectée, archivé et
tracé.
**Exceptions.** Consommateurs encore dépendants → allonger la grâce ; retrait avant
majeur → interdit.
**Doctrines liées.** [[SCC-DOC-0030]], [[SCC-DOC-0006]], [[SCC-DOC-0011]], [[SCC-DOC-0019]].
**ADR liés.** Recommandé (décision structurante).
