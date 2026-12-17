# W04 — Réception EVA, ouverture, consommation, lien au panneau (v0.1)

État : SPÉCIFIÉ. Conditionnel à la réception réelle d'EVA.

## Déroulé

| # | Étape | Agent | Rôle humain | Preuve |
|---|---|---|---|---|
| 1 | Réception contrôlée | A05 | OP1/DIR contrôlent (quantité, état, DLU, conditions de stockage) | BL original, contrôle tracé |
| 2 | Création du rouleau | A05 | — | EVA-ID + référence lot fournisseur préservée ; état ACCEPTÉ |
| 3 | Stockage conforme | A05 | DIR valide les conditions | Conditions sourcées, alerte si écart (température, humidité, exposition) |
| 4 | Ouverture | A05 (trace) | OP2/OP1 | Date d'ouverture enregistrée ; règles d'après-ouverture de la fiche fournisseur |
| 5 | Réservation pour OF | A05 | — | Reservation atomique, FEFO |
| 6 | Consommation | A05/A06 | OP2 | Mouvement SORTIE lié à l'OF et au panneau — le lien EVA ↔ panneau est maintenu jusqu'à la traçabilité finale |
| 7 | Recherche bilatérale | A07/A05 | Habilité | D'un rouleau suspect vers tous les panneaux/commandes/destinataires, et inversement (ISD-QUA-07) |

## Blocages

- EVA périmé, exposé ou stocké hors conditions → proposition de quarantaine, encours identifiés, aucune sortie (test n°3).
- Aucune consommation sans OF et sans réservation active.

## Mode dégradé

Registre manuel des rouleaux (entrée, ouverture, sortie) à double signature ; lien panneau tenu sur la fiche suiveuse papier (ISD-PRD-02 si approuvé).

**RACI** : A05(R) / OP2(C) / A07(C) / DIR(A).
