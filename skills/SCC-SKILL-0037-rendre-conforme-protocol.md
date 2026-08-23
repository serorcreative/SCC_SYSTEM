# SCC-SKILL-0037 — Rendre un composant conforme à un Protocol

| Champ | Valeur |
|-------|--------|
| **Identifiant** | SCC-SKILL-0037 |
| **Famille** | H — Fonder & Migrer |
| **Moteur(s) concerné(s)** | Cible : un composant, vers SCC_FOUNDATION |
| **Niveau de maturité** | Préparé |
| **Version** | 1.0 |

**Objectif.** Faire adopter un contrat de la Fondation par typage structurel, sans
héritage.

**Description.** Méthode de mise en conformité : exposer les méthodes attendues par un
`Protocol` (`Store`, `Source`, `Engine`…) et vérifier la conformité par un test.

**Capacités utilisées.** [[SCC-CAP-0047]].
**Doctrines concernées.** [[SCC-DOC-0024]], [[SCC-DOC-0011]].
**Prérequis.** Composant à qualifier ; Protocol cible identifié.
**Entrées.** Le composant + le Protocol visé.
**Sorties.** Le composant conforme + un test de conformité.

**Procédure générale.**
1. Choisir le Protocol cible (rôle du composant).
2. Exposer/renommer les méthodes pour correspondre à sa signature (sans héritage).
3. Vérifier `isinstance(comp, Protocol)` par un test.

**Critères de réussite.** Conformité structurelle prouvée par test ; aucune
hiérarchie d'héritage imposée.
**Limites.** `Préparé` : cibles de migration, non encore exercées.
**Invocation (BrainAI / Agents).** procédure de chantier (conception + test).
**Exemples d'utilisation.** Rendre un magasin conforme au `Protocol Store` de la
Fondation.
