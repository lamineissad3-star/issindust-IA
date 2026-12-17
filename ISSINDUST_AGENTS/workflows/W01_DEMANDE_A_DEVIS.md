# W01 — Demande client → devis validé (v0.1)

État : SPÉCIFIÉ. Flux validé à titre temporaire par DIR comme premier flux de mise en service.

## Machine d'états

```mermaid
stateDiagram-v2
    [*] --> RECUE : request.received (A00)
    RECUE --> QUALIFIEE : complétude vérifiée (A02)
    QUALIFIEE --> EN_ANALYSE : feasibility.review_requested
    QUALIFIEE --> ATTENTE_INFOS : manques listés
    ATTENTE_INFOS --> QUALIFIEE : infos reçues
    EN_ANALYSE --> FAISABLE : analyse A03 sans blocage
    EN_ANALYSE --> NON_FAISABLE : limites ou usage sensible sans preuve
    FAISABLE --> DEVIS_EN_COURS : brouillon A02
    DEVIS_EN_COURS --> REVUE_REQUISE : dossier complet
    REVUE_REQUISE --> APPROUVE : RevueContrat + DIR (contre-vérification)
    REVUE_REQUISE --> DEVIS_EN_COURS : corrections
    APPROUVE --> TRANSMIS : envoi par COM/DIR
    TRANSMIS --> ACCEPTE / REFUSE / EXPIRE
    ACCEPTE --> [*] : bascule W02
```

## Déroulé

| # | Étape | Agent | Rôle humain | Données | Événement | Sortie | Délai cible [PROPOSITION] |
|---|---|---|---|---|---|---|---|
| 1 | Réception demande | A00 | — | Demande brute | request.received | Tâche A02 | — |
| 2 | Enregistrement + qualification | A02 | COM relance client | Client, dimensions, usage, échéance, plans | request.qualified | Demande QUALIFIÉE ou ATTENTE_INFOS | 1 j ouvré |
| 3 | Analyse faisabilité | A03 | DIR si doute technique | PlanVersion original + extraction séparée | feasibility.review_requested / _completed | Analyse FAISABLE / NON_FAISABLE_MOTIFÉE | 2 j ouvrés |
| 4 | Brouillon devis | A02 | — | Catalogue approuvé + métrages A03 | quote.draft_ready | DevisVersion BROUILLON + brouillon RevueContrat | 1 j ouvré |
| 5 | Revue de contrat | A02 (prépare) | COM + contre-vérification DIR | Dossier complet | — | RevueContrat COMPLÈTE | 2 j ouvrés |
| 6 | Approbation | — | DIR | Devis versionné | quote.approved | Devis APPROUVÉ_PAR_DIR | — |
| 7 | Envoi | — | DIR (barrière offre engageante) | Devis approuvé | — | Devis TRANSMIS | — |
| 8 | Suivi réponse | A02 | COM | Retour client | quote.refused / accepté implicite | ACCEPTÉ / REFUSÉ / EXPIRÉ | selon validité |

## Décisions et blocages

- Plan ambigu ou exigence client absente → aucun devis ferme (test n°2).
- Usage sensible sans exigence documentée → [BLOQUANT], pas de devis.
- Prix absent du catalogue approuvé → [À CONFIRMER], jamais estimé.
- Toute transition APPROUVÉ/TRANSMIS/ACCEPTÉ est une décision humaine enregistrée ; A02 ne la pose jamais.

## Formulaires

ISD-COM-02 (revue de contrat) et ISD-COM-03 (faisabilité) uniquement si leur approbation locale est vérifiée ; sinon brouillons étiquetés [PROJET NON APPROUVÉ]. Lien exact vers les formulaires : impossible à fournir tant que les documents ne sont pas remis à la session [À CONFIRMER].

## Mode dégradé

Formulaire papier de demande, lecture manuelle du plan par une personne compétente, devis manuel sur modèle tableur, double signature COM/DIR — aucune étape ne dépend seule de l'IA.

## RACI (extrait)

| Activité | A02 | A03 | COM | DIR | A00 |
|---|---|---|---|---|---|
| Qualification | C | I | R | A | R (traçabilité) |
| Faisabilité | I | R | I | A | C |
| Devis | C | I | R | A | C |
| Approbation + envoi | I | I | C | R/A | C |
