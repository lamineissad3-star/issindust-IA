# W06 — Excursion de cycle ou défaut → quarantaine, étendue, NC, disposition (v0.1)

État : SPÉCIFIÉ. Conditionnel à la fabrication réelle.

## Machine d'états NC

```mermaid
stateDiagram-v2
    [*] --> OUVERTE : nc.opened (constat)
    OUVERTE --> PERIMETRE_EN_COURS : identification ascendant/descendant
    PERIMETRE_EN_COURS --> EN_QUARANTAINE : blocage proposé/validé
    EN_QUARANTAINE --> DISPOSITION_EN_REVUE : dossier complet
    DISPOSITION_EN_REVUE --> CLOTUREE : disposition humaine (rebut/retouche/dérogation/acceptation)
    DISPOSITION_EN_REVUE --> EN_QUARANTAINE : informations complémentaires
```

## Déroulé

| # | Étape | Agent | Rôle humain | Sortie |
|---|---|---|---|---|
| 1 | Constat (excursion, défaut, réclamation) | Tout agent → A07 | Habilité confirme | nc.opened |
| 2 | Mise en sécurité si critique | — | Personnes habilitées (procédure d'urgence, jamais l'IA) | Alerte + demande tracée |
| 3 | Périmètre | A07 + A05 | — | Recherche ascendante/descendant : panneaux, commandes, destinataires, quantités rapprochées (test n°14) |
| 4 | Quarantaine | A05 (applique) | Habilité décide | Lots et panneaux EN_QUARANTAINE, identifiés |
| 5 | Analyse | A07 (prépare) | Compétence technique/externe si besoin | Causes, portée des essais — jamais étendue au-delà du prouvé |
| 6 | Disposition | — | Habilité qualité | Rebut / retouche / dérogation / acceptation sous réserves — tracée |
| 7 | Actions correctives | A07 (suit) | DIR valide l'efficacité | Suivi daté |

## Blocages

- Toute disposition critique (dérogation) reste humaine ; une moyenne de score ou une majorité d'agents ne neutralise jamais une preuve de sécurité.
- Produits concernés non expédiables tant que la NC n'est pas dispositionnée.

## Mode dégradé

Registre NC papier (ISD-QUA-05 si approuvé), étiquetage physique de quarantaine, double signature.

**RACI** : A07(R) / A05(R périmètre) / OP1-OP2(C) / Habilité qualité + DIR(A).
