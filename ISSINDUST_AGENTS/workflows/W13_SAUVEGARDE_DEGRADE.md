# W13 — Sauvegarde, perte de connexion, fonctionnement dégradé, reprise sans doublons (v0.1)

État : SPÉCIFIÉ.

## Déroulé

| # | Étape | Agent | Rôle humain | Sortie |
|---|---|---|---|---|
| 1 | Sauvegardes planifiées | A11 | DIR approuve la fréquence [PROPOSITION] | Registre des sauvegardes |
| 2 | Test de restauration | A11 | DIR assiste | Test documenté (une sauvegarde non testée n'est pas une garantie) |
| 3 | Perte de connexion détectée | A00 | — | integration.failed ; tâches en exception, visibles |
| 4 | Écriture distante incertaine | A11/A00 | — | Rapprochement obligatoire avant toute nouvelle tentative (test n°11) ; aucune réécriture à l'aveugle |
| 5 | Fonctionnement dégradé | Tous | DIR active le mode | Registres manuels, barrières maintenues par double signature — les protections ne sont jamais contournées (test n°16) |
| 6 | Reprise | A00 | DIR valide la reprise | Rapprochement des registres manuels vs systèmes, doublons éliminés par idempotency_key, journal tracé |

## Règles

- Aucun effet métier doublé : l'idempotence s'applique à la reprise comme au nominal (test n°4).
- Le mode dégradé est documenté pour chaque fonction indispensable (chaque fiche d'agent, chaque workflow).

## Mode dégradé

C'est l'objet même de ce workflow : fichiers maîtres lisibles/modifiables manuellement, formulaires papier, double signature ; retour au nominal après rapprochement validé par DIR.

**RACI** : A11(R) / A00(R exceptions) / DIR(A activation/reprise).
