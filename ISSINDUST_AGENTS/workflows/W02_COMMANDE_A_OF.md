# W02 — Commande acceptée → OF planifiable (v0.1)

État : SPÉCIFIÉ. Dépendance : moyens industriels non reçus [DONNÉE VÉRIFIÉE] — aucun OF ne dépasse PLANIFIABLE tant que les moyens ne sont pas reçus, mis en service et qualifiés.

## Machine d'états (chemin du mandat, barrière intégrée)

```mermaid
stateDiagram-v2
    [*] --> OF_BROUILLON : order.accepted (DIR)
    OF_BROUILLON --> REVUE_REQUISE : préconditions vérifiées (A06)
    REVUE_REQUISE --> PLANIFIABLE : revue A03/A07 favorable
    REVUE_REQUISE --> OF_BROUILLON : corrections
    PLANIFIABLE --> AUTORISE_A_LANCER_PAR_HUMAIN : décision humaine enregistrée
    AUTORISE_A_LANCER_PAR_HUMAIN --> EN_COURS : exécution documentée (W05, lot 4)
    EN_COURS --> CONTROLES_REQUIS
    CONTROLES_REQUIS --> EN_ATTENTE_LIBERATION
    EN_ATTENTE_LIBERATION --> LIBERE_PAR_PERSONNE_HABILITEE
    LIBERE_PAR_PERSONNE_HABILITEE --> PRET_EXPEDITION
```

**Barrière bloquante actuelle** : `AUTORISE_A_LANCER_PAR_HUMAIN` inatteignable tant que l'inventaire des moyens (reçu / installé / qualifié) ne couvre pas la gamme — contrôle exécuté côté application, pas seulement dans le prompt A06.

## Déroulé

| # | Étape | Agent | Rôle humain | Données | Événement | Sortie |
|---|---|---|---|---|---|---|
| 1 | Commande acceptée | — | DIR (conditions, acompte [À CONFIRMER]) | CommandeClient, RevueContrat | order.accepted | Commande ACCEPTÉE |
| 2 | Création OF brouillon | A06 | — | Commande + gamme A03 | of.created | OF_BROUILLON + Panneaux |
| 3 | Réservations matière | A06 → A05 | — | Besoins de gamme | — | Reservation ACTIVE ou materials.shortage_detected |
| 4 | Vérification préconditions | A06 | — | Moyens, habilitations, recette | of.blocked_motif si écart | Liste des blocages explicites |
| 5 | Revue | A06 (prépare) | A03 + A07 | Dossier OF | of.ready_for_review | PLANIFIABLE ou corrections |
| 6 | Autorisation de lancement | — | DIR (technique habilitée quand OP2 existe) | Plan de charge, préconditions | — | AUTORISE_A_LANCER_PAR_HUMAIN (si barrière levée) |

## Formulaires

ISD-PRD-02 (ordre de fabrication et fiche suiveuse panneau) uniquement si approuvé localement ; sinon brouillons étiquetés [PROJET NON APPROUVÉ]. Lien exact vers le formulaire : impossible tant que les documents ne sont pas remis [À CONFIRMER].

## Mode dégradé

Registre OF manuel (cahier à double signature), vérification préconditions par liste papier, réservations au registre stock manuel — les barrières deviennent des double-contrôles humains signés.

## RACI (extrait)

| Activité | A06 | A05 | A03/A07 | DIR |
|---|---|---|---|---|
| OF brouillon | R | C | I | A |
| Réservations | C | R | I | A |
| Vérification préconditions | R | C | C | A |
| Revue | C | I | R | A |
| Lancement | I | I | C | R/A |
