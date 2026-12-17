# L1 — Architecture MVP

## 1. Architecture principale : « fichiers maîtres + table de tâches + validations humaines »

Base sans achat logiciel. Principe : **un seul maître par objet**, fichier structuré versionné, propriétaire nommé, écriture contrôlée. Les agents proposent ; l'application (même minimale : tableur verrouillé, formulaire, script vérifiable) exécute les barrières. Pas de bus d'événements complexe au départ : une table d'événements/tâches (CSV ou feuille) traitée à intervalles planifiés.

```mermaid
flowchart TB
    subgraph HUM["Rôles humains"]
        DIR["DIR — arbitres, autorisations, libérations"]
        OP1["OP1 — découpe/façonnage/lavage"]
        OP2["OP2 — assemblage/feuilletage/autocontrôle"]
        COM["COM — commercial"]
        SEC["SEC — sécurité (périmètre compétence)"]
    end

    subgraph CORE["Noyau MVP (sans achat)"]
        A00["A00 Orchestrateur<br/>table des tâches + exceptions"]
        A01["A01 Pilotage financier"]
        A02["A02 Commercial"]
        A03["A03 Méthodes/Faisabilité"]
        A04["A04 Achats"]
        A05["A05 Stocks/Traçabilité"]
        A06["A06 Planification"]
        A07["A07 Qualité"]
        A08["A08 Maintenance/HSE"]
        A09["A09 Admin/RH"]
        A10["A10 Livraison/Encaissement"]
        A11["A11 Gouvernance documentaire"]
    end

    subgraph REF["Systèmes de référence (maîtres)"]
        MC[("Clients / Demandes / Devis / Commandes")]
        MS[("Fournisseurs / BC / Réceptions")]
        MSt[("Lots verre / EVA / Mouvements / Réservations")]
        MP[("OF / Panneaux / Recettes / Charges / Contrôles")]
        MD[("Documents versionnés + statut approbation")]
        MF[("Trésorerie / Engagements / Factures / Règlements")]
    end

    VAL["Interface de validation humaine<br/>(formulaires + preuve : qui, quoi, version, quand)"]
    JAU["Journal d'audit + sauvegardes + supervision"]

    HUM --> VAL
    VAL --> CORE
    CORE --> REF
    REF --> CORE
    CORE --> JAU
    A00 --> HUM
```

- **Activation conditionnelle** : chaque agent ne tourne que sur déclencheur (événement dans la table), jamais en conversation permanente.
- **Regroupements MVP** (5 moteurs d'exécution, droits toujours séparés) : A00+A01 / A02+A03 / A04+A05+A06+A10 / A07+A08 (logiquement séparé de la production) / A09+A11.
- **Mode dégradé obligatoire** : chaque maître est lisible et modifiable manuellement (tableur + formulaire papier/numérique équivalent) sans IA ; les barrières deviennent des double-contrôles humains signés.

## 2. Alternative unique, justifiée

**Option B — application légère dédiée** (petit outil de gestion open source ou développement minimal) si le volume justifie plus tard des verrous concurrents, réservations atomiques et audit intégrés nativement. À chiffrer et arbitrer seulement après mesure du volume réel [PROPOSITION]. Critères de comparaison : coût total, réversibilité, maintenance, accès en Algérie, conformité des traitements (cadre algérien à faire analyser — [À CONFIRMER], aucune obligation d'hébergement n'est inventée).

## 3. Périmètre MVP cible

W01 (demande → devis validé) d'abord — décision DIR validée à titre temporaire — puis W02 (commande → OF planifiable), avec le contrat d'échange (`interfaces/SCHEMAS_ET_EVENEMENTS.json`) et les barrières ci-dessous. Les autres workflows suivent par lots.

## 4. Barrières de sécurité (exécutées côté application, pas seulement dans les prompts)

| Barrière | Contrôle application | Autorité humaine | Preuve exigée |
|---|---|---|---|
| Offre engageante | Devis non transmissible sans revue COM + contre-vérification DIR enregistrée | COM + DIR | Revue signée, version du devis |
| Achat | BC verrouillé sans budget/financement vérifié + autorisation DIR | DIR | Autorisation datée, budget rapproché |
| Paiement | Aucun canal de paiement accessible aux agents ; changement de RIB = double contrôle indépendant | DIR + 2e personne | Rapprochement, preuve bancaire |
| Recette | Fiche maître ISD-PRD-11 approuvée + qualification applicable exigées avant exécution | Technique habilitée | Version recette + autorisation |
| Série/feuilletage | Dossier ISD-PRD-09 complet, habilitations valides, instrument en étalonnage exigés | OP2/DIR | Enregistrement de cycle lié au panneau |
| Libération produit | Transition `LIBERE` impossible côté application sans décision d'une personne habilitée nommée, périmètre/quantités explicites | Habilité qualité | ISD-QUA-04 complété, version produit |
| Expédition | Expédition d'un produit non LIBERE refusée (erreur, pas avertissement) | Habilité | Libération + conditions convenues |
| Clôture financière | Facture « réglée » seulement sur preuve de règlement rapprochée | A09/DIR | Référence de règlement vérifiée |

En cas de conflit : une personne habilitée arbitre ; une preuve légale ou de sécurité ne peut être neutralisée par une acceptation commerciale, une moyenne de score ou la majorité des agents.

## 5. Frontières de sécurité

- Aucun agent ne commande d'équipement (automate, four, vide, interverrouillage) ; acquisitions de données machine en lecture seule, après validation technique/cybersécurité ; aucune fonction de sécurité ne dépend d'un LLM ou d'un service cloud.
- Moindre privilège par agent (voir `controles/DROITS_ET_VALIDATIONS.md`) ; aucun secret dans les prompts, messages interagents ou journaux.
- Souveraineté : cartographie stockage/sous-traitants/transferts avant toute synchronisation ; aucune obligation d'hébergement inventée.
