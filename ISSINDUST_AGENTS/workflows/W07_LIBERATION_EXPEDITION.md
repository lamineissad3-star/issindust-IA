# W07 — Contrôle → libération humaine → expédition autorisée (v0.1)

État : SPÉCIFIÉ. Conditionnel à la fabrication réelle.

## Déroulé

| # | Étape | Agent | Rôle humain | Preuve | Blocage |
|---|---|---|---|---|---|
| 1 | Dossier de contrôle complet | A07 | — | Controles + cycle + qualification + instruments valides | Courbe manquante → aucune libération (test n°7) |
| 2 | Revue de libération | A07 (prépare) | Personne habilitée nommée | quality.release_requested | Habilitation absente → blocage |
| 3 | Décision de libération | — | Habilité (périmètre et quantités explicites) | quality.release_authorized ; panneau LIBERE_PAR_PERSONNE_HABILITEE | Décision = DecisionHumaine authentifiée, jamais un booléen |
| 4 | Préparation expédition | A10 | — | Libération + emballage + transport + conditions | Un seul élément manquant → refus applicatif (test n°10) |
| 5 | Remise | A10 (trace) | DIR/délégataire | BL signé, date, destinataire | Produit non LIBERE : expédition impossible côté application |

## Règles

- Le passage en fabrication, la libération et l'expédition sont trois états distincts — aucun « terminé » ambigu.
- Changer le produit, la quantité ou le périmètre après approbation invalide la libération précédente (test n°6).

## Mode dégradé

Dossier papier signé, double signature libération/expédition, registre manuel des sorties.

**RACI** : A07(R dossier) / Habilité qualité(A libération) / A10(R logistique) / DIR(A).
