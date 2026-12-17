# L8 — Tableau de bord (v0.1)

Indicateurs réellement calculables dès que les données existent. Seuils = [PROPOSITION] à approuver, jamais des engagements acceptés. ND si données absentes (cas actuel pour la plupart : aucun moyen reçu, aucun client traité).

| # | Indicateur | Formule | Source | Fréquence [PROPOSITION] | Pilote | Seuil proposé |
|---|---|---|---|---|---|---|
| 1 | Blocages ouverts | COUNT(tâches état BLOQUE/exception) | Table des tâches (A00) | Quotidienne | DIR | > 3 ou âge > 5 j → revue |
| 2 | Validations sans décision | COUNT(approvals PENDING) + âge médian | File de validations | Quotidienne | DIR | Âge > 2 j → escalade |
| 3 | Messages en échec / non rapprochés | COUNT(integration.failed non soldés) | Journal d'audit | Quotidienne | A11 | > 0 → action |
| 4 | Fraîcheur des maîtres | Jours depuis dernière mise à jour validée (plans, recettes, catalogues, documents) | DocumentVersion + maîtres | Hebdomadaire | A11 | > 90 j → revue |
| 5 | Doublons empêchés | COUNT(idempotency_key déjà traitées) | Journal d'audit | Mensuelle | A11 | Tendance, informationnel |
| 6 | Reprises humaines | COUNT(décisions modifiant une proposition d'agent) / propositions | Journal d'audit | Mensuelle | DIR | > 30 % → revue du prompt |
| 7 | Trésorerie projetée 30/60/90 j | Somme(encaissements prouvés) − somme(décaissements engagés) par horizon | A01 (règlements rapprochés, BC autorisés) | Hebdomadaire | DIR | < couverture des engagements à 30 j → alerte immédiate (ISD-ADM-04) |
| 8 | Engagements vs disponibilités prouvées | Somme(commandes acceptées + BC autorisés) / disponibilités prouvées | A01 | Hebdomadaire | DIR | Ratio à définir avec le conseil [À CONFIRMER] |
| 9 | Marge par commande | Prix de vente − coûts réels engagés [coûts estimés = HYPOTHÈSE] | A01 | Par commande | DIR | ND avant premières commandes |
| 10 | Délai demande → devis approuvé | Date(quote.approved) − Date(request.received) | Événements W01 | Par demande | COM | Cible 6 j ouvrés [PROPOSITION] |
| 11 | Écarts de réception | COUNT(réceptions avec écart) / réceptions | A05 | Par réception | DIR | > 10 % → revue fournisseur |
| 12 | Lots en quarantaine (âge, valeur) | COUNT + SUM(valeur) des lots EN_QUARANTAINE | A05 | Hebdomadaire | A07 | > 0 → disposition en cours obligatoire |
| 13 | EVA proche péremption | COUNT(DLU − date < 60 j) | A05 | Mensuelle | A05 | Alerte FEFO renforcée |
| 14 | Habilitations/instruments valides | COUNT(valides) / COUNT(total) | A09/A08 | Mensuelle | DIR | 100 % exigé pour les étapes concernées |
| 15 | Respect des échéances OF | COUNT(OF à l'heure) / COUNT(OF planifiés) | A06 | Hebdomadaire | DIR | ND tant qu'aucun moyen reçu |
| 16 | Coût réel par workflow | Coût outillage IA/outils + temps humain, par flux | A01 (suivi séparé du plafond d'investissement) | Mensuelle | DIR | Plafond mensuel [PROPOSITION à chiffrer avec DIR] |

Rappel : la « confiance » déclarée par un modèle n'est ni une probabilité calibrée ni une preuve de conformité — aucun indicateur n'en dépend.
