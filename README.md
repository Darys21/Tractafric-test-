# Tractafric Equipment Gabon — modèle décisionnel Power BI

## Objectif métier

Le rapport doit aider le responsable commercial à répondre à deux questions :
1. Où se situe le déficit par rapport au budget et quels portefeuilles faut-il examiner ?
2. Quels clients nécessitent une action : facturer une livraison ou relancer un devis ?

## Source de données

Le classeur Excel n'est volontairement pas copié dans ce dépôt public. Sur le poste de travail, modifier le paramètre Power Query **pCheminSource** pour pointer vers le fichier `Donnees_candidat_PowerBI_2026-12-07.xlsx`.

La feuille `Exemple_pilotage` sert de référence de lecture ; elle n'est pas chargée comme table de calcul.

## Le modèle, en langage simple

Les tables de faits décrivent les activités :
- **FactVentes** : ce qui a été vendu et la marge réalisée.
- **FactObjectifs** : ce qui était prévu au budget.
- **FactDevis** : les devis émis, leur valeur et leur statut.
- **FactCarnet** : les montants du carnet à la date d'arrêté.
- **FactPSSR** : visites, objectifs et inspections TA1 des huit commerciaux terrain.
- **FactVisites** : détail des visites par compte.

Les dimensions sont les filtres communs :
- **DimMois** : période ;
- **DimAgence** : agence ;
- **DimService** : service ;
- **DimClient** : client ;
- **DimCommercial** : les 14 commerciaux numérotés.

Une dimension filtre les tables de faits qui la concernent. Les tables de faits ne sont jamais reliées directement entre elles.

## Pourquoi certaines relations n'existent pas

- Le carnet ne contient ni mois ni commercial : on ne lui invente pas ces informations.
- Les codes « Compte client » de FactVisites n'ont pas de correspondance confirmée avec les clients des autres feuilles : ils restent donc indépendants de DimClient.
- PSSR et le détail des visites sont reliés au mois et au commercial, pas à l'agence ou au service.

La dimension commerciale ne contient que les 14 commerciaux numérotés. Les lignes Marketing, Non renseigné et Code non qualifié A/B restent présentes dans les faits et dans les totaux nationaux ; elles ne sont simplement pas présentées comme des commerciaux dans la matrice.

## Règles de période

- Résultats annuels : janvier au 7 décembre 2026 ; décembre est partiel.
- Comparaison au budget et à 2025 : janvier à novembre.
- Matrice commerciale et taux de clôture : novembre 2026.
- Carnet : situation à la date d'arrêté.
- Répartition des devis par statut : toute la période extraite.

Pour conserver la matrice nationale lorsque l'agence filtre le carnet ou les devis, utiliser DimCommercial comme ligne, activer « Afficher les éléments sans données » et désactiver l'interaction du filtre d'agence sur la matrice. Le filtre d'agence continue ainsi d'agir sur le carnet et les devis sans modifier les résultats nationaux des 14 commerciaux.

## Nettoyage Power Query

La requête FactVisites supprime les cinq premières lignes de présentation puis promeut la sixième ligne comme en-tête. Les autres feuilles sont importées avec des types explicites. Les données sont gardées à leur granularité d'origine pour éviter les doubles comptages.
