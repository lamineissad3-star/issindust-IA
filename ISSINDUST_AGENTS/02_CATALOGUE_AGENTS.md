# L2 — Catalogue des agents

Rôles cibles A00–A11 (définitions dans le mandat ISSINDUST). Regroupement MVP : 5 moteurs d'exécution, droits, validations et données sensibles séparés même en moteur partagé.

## Activation par lots

| Agent | Lot d'activation | Justification | Coût/complexité attendue (sans prix inventé) |
|---|---|---|---|
| A00 + A01 | Lot 1 | Orchestration et garde-fous financiers dès le départ | Faible : table de tâches + feuille trésorerie [ESTIMATION] |
| A02 + A03 | Lot 2 | W01 nécessite qualification commerciale + faisabilité | Moyenne : analyse de plans, catalogue conditionnel |
| A04 + A05 + A06 + A10 | Lot 3 (W02, W03) | Commande → OF → approvisionnement ; moyens de fabrication non reçus → OF uniquement planifiable, jamais lancé | Moyenne |
| A07 + A08 | Lot 4 (W05, W06, W09 partiels) | Contrôle/libération actifs seulement quand la fabrication existe ; W09 (maintenance) utile dès réception équipements | Moyenne-élevée : dossiers de libération, NC |
| A09 + A11 | Lot 5 (W11, W13) | Échéances fiscales/sociales et sauvegardes actives dès le départ en mode manuel, agents ensuite | Faible |

## Prompts livrés à ce jour

| Prompt | Fichier | État |
|---|---|---|
| A00 Orchestrateur | `agents/A00_ORCHESTRATEUR.md` | SPÉCIFIÉ |
| A01 Pilotage financier | `agents/A01_PILOTAGE_FINANCIER.md` | SPÉCIFIÉ |
| A02 Commercial | `agents/A02_COMMERCIAL.md` | SPÉCIFIÉ |
| A03 Méthodes | `agents/A03_METHODES.md` | SPÉCIFIÉ |
| A04 Achats | `agents/A04_ACHATS.md` | SPÉCIFIÉ |
| A05 Stocks | `agents/A05_STOCKS.md` | SPÉCIFIÉ |
| A06 Planification | `agents/A06_PLANIFICATION.md` | SPÉCIFIÉ |
| A07 Qualité | `agents/A07_QUALITE.md` | SPÉCIFIÉ |
| A08 Maintenance/HSE | `agents/A08_MAINTENANCE_HSE.md` | SPÉCIFIÉ |
| A09 Admin/RH | `agents/A09_ADMIN_RH.md` | SPÉCIFIÉ |
| A10 Livraison | `agents/A10_LIVRAISON.md` | SPÉCIFIÉ |
| A11 Gouvernance | `agents/A11_GOUVERNANCE.md` | SPÉCIFIÉ |

Les 12 prompts sont spécifiés ; aucun n'est validé ni activé. Séparation logique maintenue : A07 distinct de A06, droits séparés dans `controles/DROITS_ET_VALIDATIONS.md`.

Aucun rôle de contrôle critique ne disparaît : A07 est maintenu comme rôle distinct et logiquement séparé de la production, activé au lot 4.
