# Données de l'atelier Data Science · Nana Tech Tour

Toutes les données sont **fictives**, créées pour apprendre, et inspirées de la réalité togolaise.
Ce sont les mêmes que celles utilisées sur le site https://nanatechtour.vercel.app.

| Fichier | Lignes | Colonnes | Utilisé dans |
|---|---|---|---|
| `transactions.csv` | 12 | id, date, heure, type, montant, region, nouveau_dest | Module 9, notebook en 7 cellules (avec défauts volontaires : montant manquant, régions mal écrites) |
| `transactions_mois.csv` | 608 | id, date, heure, type, montant, region, nouveau_dest | Histogramme, défi 3 |
| `consultations.csv` | 246 | code, date, region, sexe, age, fievre, tdr_positif | Script « dans l'ordre » (avec doublons et âges manquants) |
| `cooperatives_mais.csv` | 40 | nom, region, pluie, engrais, surface, rendement, production | Modules 4 et 6, modèle scikit-learn, boîte à moustaches, nuage de points |
| `paludisme.csv` | 216 | region, mois, tranche_age, consultations, tests_tdr, cas, taux_positivite | Courbe, carte de chaleur, tableau de bord |
| `production_agricole.csv` | 150 | region, culture, annee, surface, rendement, production | Barres, barres horizontales, tableau de bord |
| `mobile_money.csv` | 432 | region, mois, type, nb, volume, montant_moyen, fraudes | Barres groupées et empilées, aire, anneau, tableau de bord |

Unités : `pluie` en mm, `engrais` en kg/ha, `surface` en hectares, `rendement` en t/ha, `production` en tonnes,
`montant` en FCFA, `nb` en milliers de transactions, `volume` en millions de FCFA.

## Utilisation dans Google Colab
1. Ouvre https://colab.research.google.com, puis **Fichier > Importer un notebook** et choisis `Atelier_Python_NanaTech.ipynb`.
2. Exécute la première cellule : elle télécharge les 7 fichiers depuis le site.
3. Sans internet sur le site : clique sur l'icône **dossier** à gauche de Colab, puis **Importer**, et ajoute les fichiers CSV.
