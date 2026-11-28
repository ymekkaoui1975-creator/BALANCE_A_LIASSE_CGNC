# INDEX — Test du moteur sur la société fictive ATLAS NÉGOCE SARL

Société **fictive**, exercice du 01/01/2025 au 31/12/2025. Aucune donnée réelle.

## Fichiers

| Fichier | Contenu |
|---|---|
| `BG_ATLAS_NEGOCE_2025.xlsx` | Balance générale : 38 comptes, solde début / mouvements / solde fin (débit et crédit) |
| `GL_ATLAS_NEGOCE_2025.xlsx` | Grand livre : 628 lignes (Journal, Date, N° pièce, Compte, Libellé, Débit, Crédit). Journaux AN, VT, HA, BQ, CA, OD |
| `REVISION_ATLAS_NEGOCE_2025.xlsx` | Résultat attendu : classeur de révision produit par le moteur, pour comparer |
| `INDEX.md` | Ce fichier |

## Lancer le test (Windows, Python 3.11 ou plus)

1. Décompresser `compta-expert-ma.zip`, ouvrir une invite de commandes dans le dossier `compta-expert-ma`.
2. Installer : `pip install -r requirements.txt`
3. Lancer la révision :

```
python -m compta_expert test-societe-fictive\BG_ATLAS_NEGOCE_2025.xlsx test-societe-fictive\GL_ATLAS_NEGOCE_2025.xlsx --debut 2025-01-01 --fin 2025-12-31 --societe "ATLAS NEGOCE SARL" -o MA_REVISION.xlsx
```

Résultat attendu à l'écran : `27 anomalies : 3 critique, 11 majeure, 3 mineure, 10 info`.

Variante par l'API : `uvicorn compta_expert.api.main:app` puis ouvrir http://127.0.0.1:8000/docs.

Pour tester vos propres fichiers, remplacez simplement les deux fichiers Excel dans la commande.

## Anomalies volontairement glissées dans les fichiers (à retrouver dans l'onglet « Anomalies »)

| # | Anomalie introduite | Compte / pièce | Contrôle attendu | Gravité |
|---|---|---|---|---|
| 1 | Achat de matériel informatique payé 30 000 DH en espèces le 18/12 : la caisse devient créditrice | 5161 | SENS_ANORMAL + ESPECES_SEUIL | critique + majeure |
| 2 | Client GAMMA encaissé 52 000 pour une créance de 40 000 | 34210003 | SENS_ANORMAL (client créditeur) | majeure |
| 3 | Fournisseur OMEGA payé deux fois 45 000 | 44110002 | SENS_ANORMAL (fournisseur débiteur) | majeure |
| 4 | Facture SIGMA 2025-118 saisie le 10/03 et le 12/03 | HA, 6111 | DOUBLON_PIECE | majeure |
| 5 | Vente du 17/06 : TVA saisie 3 400 au lieu de 4 000 | VT2506-0099 | ECRITURE_DESEQUILIBREE + GL_DESEQUILIBRE | critique |
| 6 | La même vente est juste dans la BG : écart de 600 | 4455 | RAPPROCHEMENT_ECART | majeure |
| 7 | Frais bancaires du 05/01/2026 extraits dans le GL 2025 | 6147, 5141 | ECRITURE_HORS_EXERCICE + RAPPROCHEMENT_ECART | majeure |
| 8 | Charge de 3 600 présente en BG mais absente du GL | 6145 | COMPTE_ABSENT_GL | majeure |
| 9 | Virement reçu non identifié 7 350 | 4497 | COMPTE_ATTENTE_NON_SOLDE | majeure |
| 10 | Compte 3610 inexistant au CGNC | 3610 | COMPTE_HORS_PLAN | majeure |
| 11 | Fournitures de 48 000 (habituellement moins de 1 200) | 6125 | MONTANT_ATYPIQUE + MONTANT_ROND | mineure + info |
| 12 | Honoraires ronds de 50 000 | 6136 | MONTANT_ROND | info |
| 13 | Ligne de caisse sans libellé | 6142 | LIBELLE_VIDE | mineure |
| 14 | Dépense de caisse datée du dimanche 12/10/2025 | CA | ECRITURE_JOUR_NON_OUVRE | info |
| 15 | Avoir client passé au débit du 7111 au lieu du 7119 | 7111 | MOUVEMENT_INVERSE | info |

Les autres comptes (capital, immobilisations, stocks, banque hors écarts, salaires, CNSS...) sont sains : aucune anomalie ne doit y apparaître.

Paramètres validés : seuil d'espèces 5 000 DH (validé le 28/11/2026). Les dates des fêtes religieuses sont à ajouter chaque année dans `compta_expert/regles/parametres.json`, rubrique `jours_feries_variables` (format AAAA-MM-JJ).
