# W08 — Livraison → facture validée → règlement rapproché → relance autorisée (v0.1)

État : SPÉCIFIÉ.

## Déroulé

| # | Étape | Agent | Rôle humain | Preuve | Blocage |
|---|---|---|---|---|---|
| 1 | Preuve de livraison | A10 (trace) | DIR/délégataire | BL signé | Aucun état EXPEDIE sans preuve |
| 2 | Facture préparée | A10 (brouillon) | A09/DIR valident | HT/TVA/TTC séparés, [CALCUL] | Conditions non respectées → pas de facture |
| 3 | Facture émise | — | Validation humaine | invoice.approved | — |
| 4 | Règlement | A10/A09 (rapprochent) | DIR confirme | Preuve bancaire rapprochée (montant, devise, référence) | Promesse client ≠ encaissement (test n°15 s'applique à la trésorerie) |
| 5 | Clôture | A01 | DIR | Facture RÉGLÉE seulement sur rapprochement | Écart → exception visible |
| 6 | Relance | A10 (propose) | DIR/COM autorisent l'envoi | Relances proposées, jamais envoyées par l'agent | — |

## Règles

- Commande, fabrication, livraison, facture, encaissement : cinq états distincts.
- Tout changement de coordonnées bancaires : contrôle humain indépendant, aucun paiement automatique (test n°9).

## Mode dégradé

Facture sur modèle tableur validé, rapprochement manuel à double signature, relances manuelles.

**RACI** : A10(R) / A09(C) / A01(C) / DIR(A).
