# L4 — Dictionnaire de données — sous-ensemble W01 (v0.1)

Objets restants (Article, Fournisseur, CommandeAchat, Reception, LotVerre, RouleauEVA, MouvementStock, Reservation, OF, Panneau, RecetteVersion, Qualification, ChargeFour, FichierCourbe, Controle, NC, DecisionHumaine, Liberation, Colis, BL, Facture, Reglement, Equipement, Instrument, Habilitation, DocumentVersion, Tache) : lot 3 — NON LIVRÉ.

Règles transverses : unités explicites (pièce, m², ml, mm, DA, devise — jamais de conversion implicite) ; un maître par objet ; identifiants amont préservés (jamais remplacer un numéro de lot fournisseur) ; document original, extraction IA et interprétation toujours séparés ; toute écriture porte auteur, horodatage ISO 8601 avec fuseau et version ; mouvements validés jamais effacés (contre-mouvement tracé) ; stock accepté / réservé / en quarantaine / disponible distingués.

## Objets W01

| Objet | ID (format) | Maître / propriétaire | Champs obligatoires | Unités | États | Liens | Conservation [PROPOSITION] |
|---|---|---|---|---|---|---|---|
| Client | `CLI-AAAA-NNNN` | Fichier Clients / A02 | Raison sociale, identifiants légaux (RC, NIF — formats algériens [À CONFIRMER]), adresse, contact, conditions de paiement, devise | DA ou devise | PROSPECT, ACTIF, BLOQUÉ, ARCHIVE | → Demandes, Devis | 10 ans après dernière opération, à valider |
| Demande | `DEM-AAAA-NNNN` | Fichier Demandes / A02 | Client, date, description pièce, dimensions L×l×épaisseur, type de verre, quantité, usage (sensible : oui/non + lequel), échéance client, fichiers plans | mm, pièce, m² | REÇUE → QUALIFIÉE → EN_ANALYSE → FAISABLE / NON_FAISABLE_MOTIFÉE / DEVIS_EN_COURS / ABANDONNÉE | → Client, PlanVersion, DevisVersion | 5 ans, à valider |
| PlanVersion | `PLN-AAAA-NNNN-vN` | Fichier Plans / A03 | Fichier original (binaire + empreinte), extraction IA séparée et étiquetée comme telle, auteur extraction, date | — | ORIGINAL_REÇU, EXTRAIT, VÉRIFIÉ, INVALIDÉ | → Demande | Original jamais remplacé |
| RevueContrat | `RCV-AAAA-NNNN` | Fichier Revues / A02 | Demande, checklist de complétude des exigences, écarts, décision, revueurs (COM + contre-vérification DIR), date | — | EN_COURS, COMPLÈTE, COMPLÈTE_AVEC_RÉSERVES, REFUSÉE | → Demande, DevisVersion | 10 ans |
| DevisVersion | `DEV-AAAA-NNNN-vN` | Fichier Devis / A02 | Demande, lignes (article, qté, unité), métrage calculé, prix unitaire, remise éventuelle, TVA affichée en ligne séparée, total HT/TTC explicites, validité, hypothèses et exclusions | m², ml, pièce, DA | BROUILLON → REVUÉ → APPROUVÉ_PAR_DIR → TRANSMIS → ACCEPTÉ / REFUSÉ / EXPIRÉ | → Demande, RevueContrat, Article | 10 ans |

## Schéma SQL équivalent (extrait à valider — [PROPOSITION])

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
