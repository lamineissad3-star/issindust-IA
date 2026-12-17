# L0 — Diagnostic de départ

Statut global : **SPÉCIFIÉ — rien n'est configuré, connecté ni testé** (version 0.1, voir `REGISTRE_VERSIONS.md`).

## 1. Outils vérifiés dans la session de conception

| Élément | État | Étiquette |
|---|---|---|
| Connexion Microsoft 365 / Outlook présente | [DONNÉE VÉRIFIÉE] — réponse DIR | Comptes à identifier avant toute intégration |
| ERP ou logiciel métier existant, nom inconnu | [À CONFIRMER] — question posée, réponse manquante | Exception ouverte |
| Aucune connexion banque, comptabilité, Drive d'entreprise vérifiée | [DONNÉE VÉRIFIÉE] — inventaire session | — |
| Documents SP-01 à SP-08, MO-MET-01, pack SMQ 97 formulaires | [À CONFIRMER] — cités dans le mandat, non fournis à la session ; aucun contenu lu, aucune version vérifiée | Source : mandat ISSINDUST |
| Registre maître des codes documentaires | [À CONFIRMER] — existence et contenu non vérifiés | Idem |

Conséquence : aucun code de formulaire cité au-delà de ceux fournis littéralement dans le mandat ; aucun contenu des SP décrit sans remise du document.

## 2. Conflits et points de vigilance hérités du dossier

[DONNÉE VÉRIFIÉE — repris du mandat]

1. **SP-04 = 8,2 M DA vs plafond 8,5 M DA** : écart de 200 000 DA non affecté. Exception ouverte, arbitrage DIR, aucune allocation par défaut.
2. **Comparaison HT/TTC** : 8 000 000 DA HT (équipements) + 500 000 DA TTC (matières). Toute agrégation future affiche les deux assiettes séparément.
3. **Salaires** : 129 000 DA/mois pour 4 postes fixes, hors dirigeant et variables. Assiettes de primes/commissions non confirmées par écrit.
4. **SP-08** : simulations conditionnelles. Aucun agent ne les présente comme rentabilité ou trésorerie disponible.
5. **Financements et avantages fiscaux** : non acquis. Aucune planification sur des fonds supposés.
6. **Pack SMQ** : 97 modèles au statut « projet non approuvé ». Aucun workflow ne référence un formulaire comme applicable tant que son approbation locale n'est pas prouvée.
7. **Effectif DIR/OP1/OP2/COM/SEC** : à vérifier avant affectation. DIR valide seul aujourd'hui [DONNÉE VÉRIFIÉE — réponse DIR] : contre-vérification croisée ou externe obligatoire, proportionnée au risque.

## 3. Décisions DIR enregistrées à ce stade

| Décision | État | Portée |
|---|---|---|
| Premier flux de mise en service : W01 (demande client → devis validé) | VALIDÉ À TITRE TEMPORAIRE, révocable | Critère cible : un premier devis complet, revu et approuvé, produit sans ressaisie depuis la demande client |
| Budget informatique : croissance selon les besoins, optimisée | DONNÉE VÉRIFIÉE | Aucun achat logiciel sans approbation ; coûts récurrents suivis séparément par A01, jamais absorbés dans le plafond d'investissement |
| Hébergement : fichiers locaux + sauvegardes manuelles pour démarrer ; cadre de confidentialité à définir | PROPOSÉ À CONFIRMER | Analyse du cadre applicable (Algérie, transferts, sous-traitants) avant toute synchronisation externe |
| Moyens industriels : rien de reçu ; équipements commandés non livrés (lignes SP-04 à préciser) | DONNÉE VÉRIFIÉE | B2 (façonnage/perçage) et B4 (feuilletage EVA) conditionnels dans tous les workflows ; aucune planification de production, qualification de recette ou libération produit avant réception, mise en service et qualification réelles |

## 4. Niveaux de preuve

Tout ce qui suit dans ce dépôt est [PROPOSITION] ou [SPÉCIFIÉ]. Le terme « opérationnel » n'est utilisable que pour un périmètre explicitement défini dont les accès réels, données, droits, validations, tests, supervision, sauvegarde et mode dégradé sont vérifiés.
