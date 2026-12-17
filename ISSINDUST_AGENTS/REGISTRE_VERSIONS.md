# Registre des versions

Format : version | élément | état (états autorisés : PROPOSÉ, SPÉCIFIÉ, CONFIGURÉ_NON_TESTÉ, TESTÉ_EN_ISOLATION, VALIDÉ_PAR_HUMAIN, ACTIF_SOUS_SURVEILLANCE, BLOQUÉ, RETIRÉ) | date | auteur | commentaire.

| Version | Élément | État | Date | Auteur | Commentaire |
|---|---|---|---|---|---|
| 0.1 | L0 Diagnostic (`00_DIAGNOSTIC.md`) | SPÉCIFIÉ | 2025-12-17 | Session de conception | Non validé par DIR |
| 0.1 | L1 Architecture + barrières (`01_ARCHITECTURE.md`) | PROPOSÉ | 2025-12-17 | Session de conception | Choix d'architecture à approuver par DIR |
| 0.1 | L2 Catalogue (`02_CATALOGUE_AGENTS.md`) | PROPOSÉ | 2025-12-17 | Session de conception | Ordre des lots à approuver |
| 0.1 | Prompt A00 (`agents/A00_ORCHESTRATEUR.md`) | SPÉCIFIÉ | 2025-12-17 | Session de conception | Validation DIR + désignation suppléant requises |
| 0.1 | Prompt A02 (`agents/A02_COMMERCIAL.md`) | SPÉCIFIÉ | 2025-12-17 | Session de conception | Identité COM à confirmer |
| 0.1 | Prompt A03 (`agents/A03_METHODES.md`) | SPÉCIFIÉ | 2025-12-17 | Session de conception | Inventaire des moyens tenu à jour |
| 0.1 | Dictionnaire W01 (`donnees/DICTIONNAIRE.md`) | SPÉCIFIÉ | 2025-12-17 | Session de conception | 5 objets W01 ; reste au lot 3 |
| 0.1 | Contrat d'interagents (`interfaces/SCHEMAS_ET_EVENEMENTS.json`) | SPÉCIFIÉ | 2025-12-17 | Session de conception | Schéma v1.0, 20 événements MVP |
| 0.1 | Workflow W01 (`workflows/W01_DEMANDE_A_DEVIS.md`) | SPÉCIFIÉ | 2025-12-17 | Session de conception | Validé temporairement comme premier flux |
| 0.1 | Droits et validations (`controles/DROITS_ET_VALIDATIONS.md`) | SPÉCIFIÉ | 2025-12-17 | Session de conception | Contre-vérification DIR exigée |
| 0.1 | Plan de recette (`tests/PLAN_RECETTE.md`) | NON EXÉCUTÉ (16 cas) | 2025-12-17 | Session de conception | Protocoles livrés, aucun PASS fictif |
| 0.2 | Prompts A04, A05, A06 (`agents/`) | SPÉCIFIÉ | 2025-12-17 | Session de conception | Lot 3 — non validés par DIR |
| 0.2 | Dictionnaire achats/stock/OF (`donnees/DICTIONNAIRE.md`) | SPÉCIFIÉ | 2025-12-17 | Session de conception | 10 objets de plus ; reste lots 4-5 |
| 0.2 | Workflows W02, W03 (`workflows/`) | SPÉCIFIÉ | 2025-12-17 | Session de conception | Barrière « aucun lancement sans moyens qualifiés » intégrée |

## Livrables restants

- Lot 4 : prompts A07, A08, workflows W05, W06, W07, W09, W10, W12, objets RecetteVersion, Qualification, ChargeFour, FichierCourbe, Controle, NC, Liberation.
- Lot 4 : prompts A07, A08, workflows W05, W06, W07, W09, W10, W12.
- Lot 5 : prompts A01, A09, A10, A11, workflows W04, W08, W11, W13, objets Colis, BL, Facture, Reglement, Equipement, Instrument, Habilitation, DocumentVersion, Tache, DecisionHumaine.
- Transverses : L8 tableau de bord, L9 mise en service (GO/NO-GO), L11 guide dirigeant.
- À fournir par DIR : documents SP-01→08, registre maître, pack SMQ, nom de l'ERP/logiciel métier, identité COM et suppléants, catalogue approuvé.
