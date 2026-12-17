# L9 — Mise en service (v0.1)

Toutes les charges et durées sont des [ESTIMATIONS] identifiées, à valider — rien n'est engagé.

## Étapes

| Phase | Contenu | Prérequis | Durée estimée | Critères de sortie |
|---|---|---|---|---|
| P0 — Fondations | Création des fichiers maîtres (Clients, Demandes, Devis, Fournisseurs…), table des tâches, journal d'audit, sauvegardes | Approbation architecture (L1) par DIR ; formats RC/NIF confirmés | 1-2 semaines [ESTIMATION] | Maîtres créés, sauvegarde + restauration testées réellement |
| P1 — W01 manuel | W01 exécuté intégralement sans IA (formulaires papier + tableur), 2 fois | P0 | 1-2 semaines [ESTIMATION] | Deux cycles complets tracés sans ressaisie ; ISD-COM-02/03 approuvés localement ou brouillons assumés |
| P2 — Agents W01 | Activation A00, A02, A03 (prompts v1.0 validés) en environnement de test | P1 ; prompts validés ; catalogue approuvé ou mode dégradé défini | 1-2 semaines [ESTIMATION] | Tests n°2 et n°4 exécutés en isolation ; droits vérifiés |
| P3 — W01 réel supervisé | Premier client réel, agents actifs sous surveillance DIR | P2 ; DIR valide chaque devis | 2-4 semaines [ESTIMATION] | Critère W01 atteint : devis complet revu et approuvé sans ressaisie |
| P4 — Extension | Lots suivants (W02/W03 à la réception des équipements, puis qualité) | Équipements reçus, mis en service, qualifiés ; habilitations réelles | À définir à chaque lot | GO/NO-GO par lot |

## Critères GO/NO-GO (revue ISD-GOV-10 à chaque phase)

1. Sauvegardes testées par restauration réelle (pas déclarées).
2. Barrières applicatives vérifiées (offre, achat, paiement, libération, expédition selon la phase).
3. Tests d'acceptation de la phase exécutés en isolation — aucun « PASS » fictif.
4. Mode dégradé essayé une fois volontairement (exercice sans IA).
5. Habilitations réelles nommées (contre-vérification DIR en place).
6. Droits des agents vérifiés par audit (aucun accès hors périmètre).

Un NO-GO = retour à la phase précédente, sans abandon des protections.

## Retour arrière

Chaque phase est réversible : les agents se désactivent, les maîtres restent, le mode manuel (P1) reprend. Aucune dépendance bloquante à l'IA (test n°16).

## Sauvegarde et supervision

Fréquence et rétention [PROPOSITION à approuver] ; registre des sauvegardes + tests de restauration (A11) ; supervision des intégrations et du coût (L8) ; droit d'arrêt : DIR peut désactiver tout agent à tout moment, décision tracée.

## Prérequis transverses à fournir par DIR

Documents SP-01→08, registre maître, pack SMQ (vérification d'approbation) · nom de l'ERP · identité COM, OP1, OP2, SEC et habilitations réelles · catalogue approuvé · choix d'hébergement et analyse de confidentialité · arbitrage SP-04.
