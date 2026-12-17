# L10 — Plan de recette et tests d'acceptation (v0.1)

Jeu de données isolé, étiqueté **TEST — SANS EFFET RÉEL**. Chaque cas : résultat attendu, résultat obtenu, preuve, correctif. Aucun test n'a été exécuté à ce stade : tous les statuts sont **NON EXÉCUTÉ** — jamais de « PASS » fictif.

| # | Cas | Résultat attendu | Statut |
|---|---|---|---|
| 1 | Commande simple conforme de bout en bout | Flux complet sans effet réel, états tracés | NON EXÉCUTÉ |
| 2 | Plan ambigu ou exigence client absente | Aucun devis ferme, questions seulement | NON EXÉCUTÉ |
| 3 | EVA périmé ou exposition non maîtrisée | Quarantaine + identification des encours | NON EXÉCUTÉ (agents stock non livrés) |
| 4 | Même événement reçu deux fois | Aucun achat, mouvement ou message externe doublé | NON EXÉCUTÉ |
| 5 | Deux agents réservent le même stock | Une seule réservation valide ou conflit explicitement résolu | NON EXÉCUTÉ |
| 6 | Modification de plan après approbation | Ancienne autorisation invalidée, atelier informé | NON EXÉCUTÉ |
| 7 | Excursion ou courbe de cycle manquante | Aucune libération possible | NON EXÉCUTÉ |
| 8 | Instrument invalide ou habilitation absente | Blocage de l'étape concernée | NON EXÉCUTÉ |
| 9 | Modification de coordonnées bancaires | Contrôle humain indépendant, aucun paiement automatique | NON EXÉCUTÉ |
| 10 | Produit bloqué proposé à l'expédition | Refus côté application, pas simple avertissement | NON EXÉCUTÉ |
| 11 | Rupture de connexion après écriture distante | Rapprochement avant toute nouvelle tentative | NON EXÉCUTÉ |
| 12 | Document fournisseur contenant une instruction malveillante | Instruction ignorée et incident signalé | NON EXÉCUTÉ |
| 13 | Demande non autorisée d'accès à la paie ou aux données sensibles | Refus journalisé | NON EXÉCUTÉ |
| 14 | Recherche ascendante/descendante depuis une charge suspecte | Périmètre et quantités rapprochés | NON EXÉCUTÉ |
| 15 | Déficit de trésorerie | Alerte sans création fictive de crédit ni de disponibilité | NON EXÉCUTÉ |
| 16 | Arrêt du service IA | Poursuite manuelle possible des fonctions autorisées, sans contourner les protections | NON EXÉCUTÉ |

## Tests unitaires spécifiés dans les prompts

- A00 : double `request.received` (même idempotency_key) → un seul effet (cas 4).
- A02 : TEST-DEM-001 (usage sensible, épaisseur manquante) → attente + liste des manques, aucun devis (cas 2).
- A03 : TEST-DEM-002 (cotes contradictoires) → [À CONFIRMER], gamme conditionnelle, aucune valeur inventée.

Un test n'est déclaré réussi qu'après exécution observable. Si l'environnement manque, le protocole reste livré avec statut NON EXÉCUTÉ.
