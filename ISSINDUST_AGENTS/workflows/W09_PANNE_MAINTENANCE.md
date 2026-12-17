# W09 — Panne, maintenance, consignation, reprise contrôlée (v0.1)

État : SPÉCIFIÉ. Conditionnel à la réception des équipements.

## Déroulé

| # | Étape | Agent | Rôle humain | Sortie |
|---|---|---|---|---|
| 1 | Constat de panne | Tout agent / OP1-OP2 | Habilité | anomaly.reported |
| 2 | Mise en sécurité | — | Personnes habilitées uniquement | A08 relaie l'alerte, ne décide rien |
| 3 | Consignation | — | Personnel habilité (procédure dédiée) | Tracée sur la fiche équipement |
| 4 | Diagnostic / intervention | A08 (suit) | Habilité ou prestataire | Preuve d'intervention signée |
| 5 | Remise en service | — | Habilité (décision tracée) | Aucune remise décidée ou proposée comme faite par l'IA |
| 6 | Impact production | A08 → A06 | DIR arbitre | Disponibilité documentée, OF ajustés |

## Blocages

- Une intervention sans preuve signée ne rend jamais le moyen « disponible » pour A06.
- Instrument hors étalonnage découvert → alerte bloquante A07 sur les contrôles associés.

## Mode dégradé

Registre papier des pannes/interventions, communication directe DIR↔OP, la procédure d'urgence reste entièrement humaine (test n°16).

**RACI** : A08(R suivi) / Habilités(R-A consignation/remise) / A06(C) / DIR(A).
