# W05 — OF → fabrication documentée et dossier de contrôle (v0.1)

État : SPÉCIFIÉ. **Totalement conditionnel** : aucun moyen reçu, mis en service ou qualifié [DONNÉE VÉRIFIÉE]. Aucune exécution réelle avant levée de la barrière de W02.

## Préconditions de démarrage (toutes obligatoires)

OF AUTORISE_A_LANCER_PAR_HUMAIN · matière réservée · recette versionnée approuvée (ISD-PRD-11) · qualification applicable (ISD-PRD-12) · habilitations valides · instruments en étalonnage · dossier disponible (test n°8).

## Déroulé

| # | Étape | Agent | Rôle humain | Preuve |
|---|---|---|---|---|
| 1 | Autorisation de lancement | — | DIR / technique habilitée | DecisionHumaine liée à l'OF |
| 2 | Exécution des étapes de gamme | A06 (trace) | OP1/OP2 exécutent | Chaque étape : exécuté ≠ déclaré — preuve signée |
| 3 | Cycle de feuilletage EVA | A06 (collecte) | OP2 | ISD-PRD-09 : courbe de charge liée au panneau (ChargeFour + FichierCourbe) |
| 4 | Autocontrôles | A07 (prépare) | OP2 selon habilitations | Résultats tracés, instruments identifiés |
| 5 | Constitution du dossier de contrôle | A07 | — | Controles liés au panneau ; toute pièce manquante → dossier incomplet |

## Blocages

- Aucun démarrage automatique de machine : les agents ne commandent rien (four, vide, interverrouillage) ; acquisitions de données en lecture seule après validation technique/cybersécurité [À FAIRE].
- Excursion de cycle ou défaut → W06, jamais de contournement.
- Aucune modification de recette en cours de fabrication (W12 pour tout changement).

## Mode dégradé

Fiche suiveuse papier (ISD-PRD-02), relevé de cycle manuel ou lecture directe de l'enregistreur, dossier de contrôle papier signé — barrières maintenues par double signature.

**RACI** : A06(R) / OP1/OP2(R exécution) / A07(C) / DIR(A).
