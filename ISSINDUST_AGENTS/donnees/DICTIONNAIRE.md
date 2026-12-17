# L4 — Dictionnaire de données — sous-ensembles W01 (v0.1) et achats/stock/OF (v0.2)

Objets restants (RecetteVersion, Qualification, ChargeFour, FichierCourbe, Controle, NC, DecisionHumaine, Liberation, Colis, BL, Facture, Reglement, Equipement, Instrument, Habilitation, DocumentVersion, Tache) : lots 4-5 — NON LIVRÉS.

Règles transverses : unités explicites (pièce, m², ml, mm, DA, devise — jamais de conversion implicite) ; un maître par objet ; identifiants amont préservés (jamais remplacer un numéro de lot fournisseur) ; document original, extraction IA et interprétation toujours séparés ; toute écriture porte auteur, horodatage ISO 8601 avec fuseau et version ; mouvements validés jamais effacés (contre-mouvement tracé) ; stock accepté / réservé / en quarantaine / disponible distingués.

## Objets W01

| Objet | ID (format) | Maître / propriétaire | Champs obligatoires | Unités | États | Liens | Conservation [PROPOSITION] |
|---|---|---|---|---|---|---|---|
| Client | `CLI-AAAA-NNNN` | Fichier Clients / A02 | Raison sociale, identifiants légaux (RC, NIF — formats algériens [À CONFIRMER]), adresse, contact, conditions de paiement, devise | DA ou devise | PROSPECT, ACTIF, BLOQUÉ, ARCHIVE | → Demandes, Devis | 10 ans après dernière opération, à valider |
| Demande | `DEM-AAAA-NNNN` | Fichier Demandes / A02 | Client, date, description pièce, dimensions L×l×épaisseur, type de verre, quantité, usage (sensible : oui/non + lequel), échéance client, fichiers plans | mm, pièce, m² | REÇUE → QUALIFIÉE → EN_ANALYSE → FAISABLE / NON_FAISABLE_MOTIFÉE / DEVIS_EN_COURS / ABANDONNÉE | → Client, PlanVersion, DevisVersion | 5 ans, à valider |
| PlanVersion | `PLN-AAAA-NNNN-vN` | Fichier Plans / A03 | Fichier original (binaire + empreinte), extraction IA séparée et étiquetée comme telle, auteur extraction, date | — | ORIGINAL_REÇU, EXTRAIT, VÉRIFIÉ, INVALIDÉ | → Demande | Original jamais remplacé |
| RevueContrat | `RCV-AAAA-NNNN` | Fichier Revues / A02 | Demande, checklist de complétude des exigences, écarts, décision, revueurs (COM + contre-vérification DIR), date | — | EN_COURS, COMPLÈTE, COMPLÈTE_AVEC_RÉSERVES, REFUSÉE | → Demande, DevisVersion | 10 ans |
| DevisVersion | `DEV-AAAA-NNNN-vN` | Fichier Devis / A02 | Demande, lignes (article, qté, unité), métrage calculé, prix unitaire, remise éventuelle, TVA affichée en ligne séparée, total HT/TTC explicites, validité, hypothèses et exclusions | m², ml, pièce, DA | BROUILLON → REVUÉ → APPROUVÉ_PAR_DIR → TRANSMIS → ACCEPTÉ / REFUSÉ / EXPIRÉ | → Demande, RevueContrat, Article | 10 ans |

## Objets achats/stock/OF (lot 3)

| Objet | ID (format) | Maître / propriétaire | Champs obligatoires | Unités | États | Liens | Conservation [PROPOSITION] |
|---|---|---|---|---|---|---|---|
| Article | `ART-NNNN` | Catalogue approuvé / A03 (création) | Désignation, famille, type verre, épaisseur, unité de vente, prix de référence (source catalogues approuvés uniquement) | m², ml, pièce, mm | PROJET, APPROUVÉ, RETIRÉ | → DevisVersion, CommandeAchat | Historique conservé |
| Fournisseur | `FRN-AAAA-NNNN` | Fichier Fournisseurs / A04 | Raison sociale, identifiants légaux [À CONFIRMER formats], contact, conditions, évaluation sourcée et datée | devise | CANDIDAT, VALIDÉ, BLOQUÉ, ARCHIVE | → CommandeAchat, Reception | 10 ans |
| CommandeAchat | `BC-AAAA-NNNN` | Fichier Achats / A04 | Fournisseur, lignes (article, qté, unité, prix), montants HT/TVA/TTC séparés, conditions, référence besoin, autorisation DIR | devise | BROUILLON → AUTORISÉ_PAR_DIR → TRANSMIS → CONFIRMÉ_FOURNISSEUR → RÉCEPTIONNÉ_PARTIEL / RÉCEPTIONNÉ_TOTAL → FACTURÉ → RÉGLÉ (rapproché) ; ANNULE | → Fournisseur, Reception, Facture | 10 ans |
| Reception | `RCP-AAAA-NNNN` | Fichier Réceptions / A05 | BC, date, lignes reçues vs commandées, écarts, contrôles quantité/état, BL original conservé | pièce, m², ml, kg | EN_ATTENTE, CONTRÔLÉE, RÉCEPTIONNÉE_PARTIELLE, RÉCEPTIONNÉE_TOTALE, LITIGE | → CommandeAchat, LotVerre, RouleauEVA | 10 ans |
| LotVerre | `LOT-AAAA-NNNN` | Fichier Stocks / A05 | Référence lot fournisseur (préservée, lien amont), type, épaisseur, dimensions, superficie, réception d'origine | mm, m² | ACCEPTÉ, EN_QUARANTAINE, CONSOMMÉ, BLOQUÉ | → Reception, MouvementStock, Panneau | Durée de vie produit + 10 ans [À VALIDER] |
| RouleauEVA | `EVA-AAAA-NNNN` | Fichier Stocks / A05 | Référence lot fournisseur (préservée), largeur, épaisseur, DLU/péremption, conditions de stockage, date d'ouverture le cas échéant, exposition | mm, ml, m² | ACCEPTÉ, EN_QUARANTAINE, OUVERT, CONSOMMÉ, BLOQUÉ | → Reception, MouvementStock, Panneau | Idem |
| MouvementStock | `MVT-AAAA-NNNN` | Fichier Stocks / A05 | Type (ENTRÉE, SORTIE, CONTRE-MOUVEMENT), lot, quantité, unité, OF ou motif, auteur, horodatage ISO 8601 + fuseau | pièce, m², ml, kg | VALIDÉ (non effaçable) | → Lot, OF | 10 ans |
| Reservation | `RSV-AAAA-NNNN` | Fichier Stocks / A05 | OF, lot, quantité, unité, version d'entité à la création | pièce, m², ml | ACTIVE, CONSOMMÉE, ANNULÉE | → OF, Lot | Historique |
| OF | `OF-AAAA-NNNN` | Fichier OF / A06 | CommandeClient, gamme version, panneaux, préconditions matière/moyens/habilitation/recette, preuves d'étapes | pièce, m², heure | OF_BROUILLON → REVUE_REQUISE → PLANIFIABLE → AUTORISE_A_LANCER_PAR_HUMAIN → EN_COURS → CONTROLES_REQUIS → EN_ATTENTE_LIBERATION → LIBERE_PAR_PERSONNE_HABILITEE → PRET_EXPEDITION ; transverses : BLOQUE, QUARANTAINE, ANNULE, ARCHIVE | → Commande, Panneau, Reservation | 10 ans |
| Panneau | `PNL-AAAA-NNNN` | Fichier OF / A06 | OF, dimensions, lot verre, lot EVA, recette version (quand applicable), preuves de cycle | mm, m² | EN_COURS, CONTROLES_REQUIS, EN_ATTENTE_LIBERATION, LIBERE, PRET_EXPEDITION, EXPEDIE, QUARANTAINE | → OF, Lots, Controle, Colis | Durée de vie produit + 10 ans |

## Règles d'intégrité stock (lot 3)

- Les 4 niveaux (accepté, réservé, en quarantaine, disponible) sont des champs distincts ; disponible = accepté − réservé, jamais supérieur.
- Réservation et sortie : atomiques, avec verrouillage ou version attendue (double réservation et écrasement concurrent impossibles ; échec → conflit explicite).
- Mouvement validé : jamais effacé ; correction par contre-mouvement tracé référençant l'original.
- Numéros de lot fournisseur préservés ; l'ID interne s'ajoute, ne remplace jamais.
- FEFO pour l'EVA (premier périmé, premier sorti, sous conditions de stockage), FIFO pour le verre ; exception motivée et tracée.

## Schéma SQL équivalent (extrait stock — [PROPOSITION])

```sql
CREATE TABLE reservation (
  id TEXT PRIMARY KEY,
  of_id TEXT NOT NULL REFERENCES of(id),
  lot_id TEXT NOT NULL,
  quantite NUMERIC(12,3) NOT NULL CHECK (quantite > 0),
  unite TEXT NOT NULL CHECK (unite IN ('pièce','m²','ml','kg')),
  lot_version INTEGER NOT NULL,
  etat TEXT NOT NULL CHECK (etat IN ('ACTIVE','CONSOMMÉE','ANNULÉE')),
  cree_par TEXT NOT NULL, cree_le TIMESTAMPTZ NOT NULL,
  UNIQUE (of_id, lot_id, lot_version, etat_active_guard) DEFERRABLE INITIALLY DEFERRED
);
```

L'unicité effective (une seule réservation ACTIVE par OF/lot) est appliquée côté application avec verrouillage ou version attendue ; le schéma ci-dessus est un extrait pédagogique à affiner avant tout usage réel.

## Schéma SQL équivalent (extrait devis — [PROPOSITION])

```sql
CREATE TABLE devis_version (
  id TEXT PRIMARY KEY,              -- DEV-AAAA-NNNN-vN
  demande_id TEXT NOT NULL REFERENCES demande(id),
  revision INTEGER NOT NULL,
  statut TEXT NOT NULL CHECK (statut IN
    ('BROUILLON','REVUÉ','APPROUVÉ_PAR_DIR','TRANSMIS','ACCEPTÉ','REFUSÉ','EXPIRÉ')),
  total_ht_da NUMERIC(14,2), total_tva_da NUMERIC(14,2), total_ttc_da NUMERIC(14,2),
  devise TEXT NOT NULL DEFAULT 'DA',
  valide_jusquau DATE NOT NULL,
  cree_par TEXT NOT NULL, cree_le TIMESTAMPTZ NOT NULL,
  CHECK (abs((total_ht_da + total_tva_da) - total_ttc_da) < 0.01),
  UNIQUE (demande_id, revision)
);
```
