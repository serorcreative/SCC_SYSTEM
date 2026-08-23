# SCC-WF-0007 — Onboarder une nouvelle source

| Champ | Valeur |
|-------|--------|
| **Identifiant** | SCC-WF-0007 |
| **Domaine** | B — Construction & Livraison |
| **Moteurs SCC concernés** | INGESTION |
| **Acteurs concernés** | architecte (humain) + assistant IA |
| **Déclencheur** | besoin d'ingérer un nouveau type de source |
| **Niveau de maturité** | Défini |
| **Version** | 1.0 |

**Objectif.** Rendre une nouvelle source ingérable via un connecteur dédié.

**Description.** Plan d'ajout d'un connecteur respectant l'interface commune, puis
validation par une ingestion d'essai.

**Préconditions.** Type de source caractérisé (extensions, format) ; chantier ouvert
sur INGESTION.
**Postconditions.** Connecteur disponible ; source ingérable de bout en bout.
**Entrées.** La spécification du nouveau type de source.
**Sorties.** Un connecteur enregistré + une ingestion d'essai réussie.

**Skills utilisés.** [[SCC-SKILL-0036]], [[SCC-SKILL-0001]], [[SCC-SKILL-0031]].
**Capacités utilisées.** [[SCC-CAP-0001]], [[SCC-CAP-0047]].

**Étapes détaillées.**
1. Définir le connecteur (nom, catégorie, extensions) conforme à l'interface commune.
2. L'enregistrer dans le registre de connecteurs ([[SCC-SKILL-0036]]) — cœur inchangé.
3. Ajouter les tests du connecteur (découverte, récupération).
4. Valider par une ingestion d'essai ([[SCC-SKILL-0001]]) sur une **fixture**.
5. Revue ([[SCC-WF-0016]]) puis évolution du module ([[SCC-WF-0006]]).

**Points de contrôle.** Interface commune respectée ; extension **sans modifier** le
pipeline ; essai sur fixtures (aucune donnée réelle).
**Critères de réussite.** Connecteur enregistré, testé ; ingestion d'essai réussie.
**Exceptions.** Format non couvert par un extracteur → cataloguer en référence
([[SCC-SKILL-0005]]) ou planifier un extracteur dédié.
**Doctrines liées.** [[SCC-DOC-0026]], [[SCC-DOC-0022]], [[SCC-DOC-0018]].
**ADR liés.** Aucun à ce jour.
