# SCC-WF-0006 — Évolution d'un module

| Champ | Valeur |
|-------|--------|
| **Identifiant** | SCC-WF-0006 |
| **Domaine** | B — Construction & Livraison |
| **Moteurs SCC concernés** | le module à faire évoluer |
| **Acteurs concernés** | architecte (humain) + assistant IA |
| **Déclencheur** | besoin d'ajout rétrocompatible sur un module stable |
| **Niveau de maturité** | Défini |
| **Version** | 1.0 |

**Objectif.** Ajouter une capacité à un module stable **sans casser** ses consommateurs.

**Description.** Plan d'évolution additive, dans un chantier dédié : le module cesse
d'être gelé le temps du chantier, l'évolution est rétrocompatible et versionnée.

**Préconditions.** Module au statut Stable ; évolution rétrocompatible souhaitée ;
tests verts avant démarrage.
**Postconditions.** Module en version mineure supérieure ; consommateurs intacts.
**Entrées.** Une demande d'évolution rétrocompatible.
**Sorties.** Nouvelle version mineure livrée + changelog.

**Skills utilisés.** [[SCC-SKILL-0031]], [[SCC-SKILL-0032]], [[SCC-SKILL-0038]],
[[SCC-SKILL-0039]].
**Capacités utilisées.** [[SCC-CAP-0049]], [[SCC-CAP-0052]], [[SCC-CAP-0053]].

**Étapes détaillées.**
1. *(humain)* Ouvrir un chantier dédié ; confirmer la **rétrocompatibilité**.
2. Ajouter la capacité (champ optionnel, nouvelle fonction) — jamais de retrait.
3. Étendre les tests ; garantir l'absence de régression.
4. Mettre à jour la documentation et le changelog (mineur).
5. Revue ([[SCC-WF-0016]]) puis publication ([[SCC-WF-0005]]).

**Points de contrôle.** Aucune rupture de contrat ; `schema_version` mineure
incrémentée ; consommateurs existants toujours verts.
**Critères de réussite.** Évolution additive livrée ; rétrocompatibilité prouvée ;
version mineure taguée.
**Exceptions.** Rupture nécessaire → bascule vers [[SCC-WF-0018]] (version majeure +
ADR).
**Doctrines liées.** [[SCC-DOC-0010]], [[SCC-DOC-0004]], [[SCC-DOC-0028]].
**ADR liés.** Requis si l'évolution devient rupteur.
