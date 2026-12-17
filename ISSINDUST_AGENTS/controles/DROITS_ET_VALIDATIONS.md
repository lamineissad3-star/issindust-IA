# L7 — Matrice des droits et validations (v0.1, périmètre lots 1-2)

## Droits par agent (agents livrés)

| Agent | Lecture | Écriture | Interdits absolus |
|---|---|---|---|
| A00 | Tous les maîtres (besoin de routage) | Table événements/tâches, file d'exceptions, rapport dirigeant | Écriture maîtres métier ; données paie/bancaires/médicales ; fonctions de sécurité ; commande d'équipement ; validation de ses propres demandes critiques |
| A02 | Clients, Demandes, Devis, Revues, plans, catalogue (si approuvé) | Fiches Client, Demande, DevisVersion BROUILLON, brouillon RevueContrat | Envoi au client ; états APPROUVÉ/TRANSMIS/ACCEPTÉ ; prix du catalogue ; stock, production, comptabilité ; paie/banque |
| A03 | Plans, catalogue, moyens, recettes | Brouillons faisabilité, gammes, calculs de métrage | Devis (lecture), Commande, Stock, recette approuvée ; validation de performance ou solution structurelle |
| A04 | Fournisseurs, besoins, réceptions, budget (via A01), catalogues | Fiches Fournisseur sourcées, CommandeAchat BROUILLON, relances, rapprochements | État AUTORISÉ/TRANSMIS d'un BC ; stock, OF, comptabilité ; tout canal bancaire ; fournisseur ou prix inventé |
| A05 | BC, OF, besoins, fiches stockage | Réceptions, Lots, Mouvements, Réservations, propositions de quarantaine | Sortie de quarantaine ; OF, devis, comptabilité ; effacement de mouvement validé ; coupure du lien amont fournisseur |
| A06 | Commandes, gammes, stock, moyens, habilitations, recettes | OF, Panneaux, plan de charge, tâches de preuves | État au-delà de PLANIFIABLE sans moyens qualifiés ; démarrage machine ; recette ; stock, devis, libération |
| A07 | Périmètre production et qualité (lecture) | Controle, NC, dossiers de libération BROUILLON, propositions de blocage | État LIBERE ; dérogation ; certification ; extension de portée d'essai ; recette, OF, stock, devis |
| A08 | Équipements, instruments, moyens, anomalies | Fiches Equipement/Instrument, plannings proposés, registre d'anomalies | Consignation/déconsignation/remise en service ; commande d'équipement ; disponibilité sans preuve ; santé individuelle |
| A09 | Registre administratif, habilitations, documents, factures | Registre pièces/échéances, dossiers préparés, fiches Habilitation (sur décision tracée) | Déclaration/dépôt officiel ; bulletin de paie ; diagnostic médical ; envoi aux administrations ; écriture comptable de destination |
| A10 | Commandes, libérations, factures, règlements | Brouillons Colis/BL/Facture, rapprochements, relances proposées | Expédition de produit non LIBERE ; encaissement sans preuve ; canal bancaire ; RIB ; écriture comptable |
| A11 | Tous documents et versions | DocumentVersion, registre de sauvegardes, rapports qualité de données | Accès illimité ; suppression d'historique ; publication sans arbitrage DIR ; document applicable sans approbation vérifiée |

## Barrières applicatives (rappel — détail dans `01_ARCHITECTURE.md`)

Offre engageante (COM+DIR) · Achat (DIR + budget vérifié) · Paiement (canal bancaire hors agents, double contrôle RIB) · Recette (ISD-PRD-11 + qualification) · Série (ISD-PRD-09 + habilitations) · Libération (habilité qualité, périmètre explicite) · Expédition (refus applicatif si non LIBERE) · Clôture financière (rapprochement prouvé).

## Sensibilité des données

| Classification | Exemples | Accès |
|---|---|---|
| PUBLIC | Documents approuvés publiables | Tous agents en lecture |
| INTERNE | Demandes, devis, plans clients, OF | Agents du périmètre concerné |
| CONFIDENTIEL | Paie, données bancaires, médicales, pièces administratives | Aucun agent ; interface de validation humaine uniquement |

## Autorités humaines

Toute autorisation critique provient d'un enregistrement `DecisionHumaine` authentifié (personne habilitée, contenu/version, périmètre, date, validité) du service de validation — jamais d'un booléen ni d'une phrase d'un agent. Un changement significatif invalide l'approbation précédente. DIR valide seul aujourd'hui : contre-vérification croisée ou externe obligatoire (devis usage sensible, paiements, changements de RIB, libérations).

## En cas de conflit

Une personne habilitée arbitre. Une preuve légale ou de sécurité applicable ne peut être neutralisée par une acceptation commerciale, une moyenne de score ou la majorité des agents.
