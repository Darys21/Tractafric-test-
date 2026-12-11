# Expliquer le modèle en entretien

## Le besoin métier

Le responsable ne veut pas seulement savoir combien l'entreprise a vendu. Il veut comprendre où le budget n'est pas atteint et quelles actions concrètes peuvent améliorer la situation.

## Comment le modèle répond au besoin

On sépare les sujets parce qu'ils ne décrivent pas la même chose :
- les ventes mesurent le réalisé ;
- les objectifs donnent la cible ;
- les devis montrent les opportunités ;
- le carnet donne les commandes et livraisons à traiter ;
- les KPI PSSR mesurent l'activité terrain.

Les dimensions (mois, agence, service, client et commercial) sont des listes de référence qui permettent de filtrer les différents sujets de façon cohérente.

## Pourquoi ne pas tout mettre dans une seule table ?

Les tables n'ont pas le même niveau de détail. Une ligne de vente correspond à un mois, une agence, un service, un client et un commercial. Une ligne PSSR correspond à un mois et un commercial. Une ligne du carnet ne possède pas de commercial. Fusionner ces données créerait des répétitions ou des affectations fausses.

## Exemple de lecture décisionnelle

1. Comparer le CA réalisé au budget pour localiser le déficit.
2. Descendre de l'agence au portefeuille commercial, puis au client.
3. Examiner le carnet pour repérer les livraisons déjà effectuées mais non facturées.
4. Examiner les devis en cours pour cibler les relances.
5. Croiser ces informations pour proposer une action, sans confondre chiffre d'affaires, devis et carnet.

## Limites assumées

- Le carnet est une photographie à la date d'arrêté, pas une série mensuelle.
- Le détail des visites contient des comptes sans correspondance client confirmée.
- Les commerciaux non suivis dans PSSR doivent afficher « Non applicable » pour les visites et inspections, et non zéro.
- Les lignes sans commercial numéroté restent dans les totaux globaux.
