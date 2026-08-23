# SCC-SKILL-0033 — Envelopper un objet existant (from_legacy)

| Champ | Valeur |
|-------|--------|
| **Identifiant** | SCC-SKILL-0033 |
| **Famille** | H — Fonder & Migrer |
| **Moteur(s) concerné(s)** | SCC_FOUNDATION (cible : tous) |
| **Niveau de maturité** | Préparé |
| **Version** | 1.0 |

**Objectif.** Convertir un objet d'un moteur existant en `SccObject`, sans modifier le
moteur.

**Description.** Méthode d'absorption : le pont `from_legacy` mappe les champs
connus, reporte l'inconnu en métadonnées, conserve statut et provenance — point
d'entrée de toute migration.

**Capacités utilisées.** [[SCC-CAP-0041]], [[SCC-CAP-0043]], [[SCC-CAP-0044]].
**Doctrines concernées.** [[SCC-DOC-0011]], [[SCC-DOC-0025]], [[SCC-DOC-0028]].
**Prérequis.** Un dict d'objet d'un moteur (mémoire, connaissance…).
**Entrées.** Un dict d'objet + le type et le module d'origine.
**Sorties.** Un `SccObject` équivalent, estampillé `schema_version`.

**Procédure générale.**
1. Fournir le dict et son `kind`/`module`.
2. Appeler `SccObject.from_legacy` ([[SCC-CAP-0041]]).
3. Vérifier les champs mappés ; l'inconnu est conservé sous métadonnées.

**Critères de réussite.** `SccObject` cohérent ; provenance/relations préservées ;
moteur source **inchangé**.
**Limites.** `Préparé` : les moteurs ne produisent pas encore d'`SccObject` (RF-007).
**Invocation (BrainAI / Agents).** `envelopper(objet, kind, module)` → `SccObject`.
**Exemples d'utilisation.** Absorber un objet mémoire pour l'exposer via l'enveloppe
universelle.
