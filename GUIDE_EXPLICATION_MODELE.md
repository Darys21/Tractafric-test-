# Présentation du modèle et du rapport Power BI — Tractafric Equipment Gabon

> **But de ce document :** expliquer simplement la démarche suivie pour construire le modèle de données et la première page du rapport, puis fournir les repères techniques nécessaires pour retrouver ou reproduire les réglages dans Power BI Desktop.
>
> Le document décrit l'architecture et les visuels présents dans le PBIP du dépôt. Les points signalés comme « à valider » ne doivent pas être considérés comme déjà testés dans Power BI Desktop.

## 1. Le besoin métier : partir des questions, pas des graphiques

Le rapport est conçu pour aider le responsable commercial à préparer et conduire le pilotage de l'activité.

Il doit notamment permettre de répondre à deux questions :

1. **Où se situe l'écart entre le chiffre d'affaires réalisé et le budget ?** Il faut pouvoir repérer les agences et les portefeuilles commerciaux qui expliquent les écarts.
2. **Quelles actions commerciales peuvent être engagées ?** Il faut repérer les devis à suivre et les commandes livrées qui restent à facturer.

La démarche consiste donc à transformer plusieurs fichiers de suivi en une base cohérente, puis à présenter les informations dans un ordre facile à comprendre : situation globale, tendance, comparaison des agences et détail des portefeuilles.

## 2. Les données de départ

Le modèle part du classeur Excel **Donnees_candidat_PowerBI_2026-12-07.xlsx**. Il contient plusieurs feuilles qui décrivent des sujets différents :

| Feuille Excel | Ce qu'elle apporte | Utilisation dans le modèle |
|---|---|---|
| Ventes | Chiffre d'affaires et marge réalisés | FactVentes |
| Objectifs | Budget de chiffre d'affaires | FactObjectifs |
| KPI_PSSR | Activité mensuelle des commerciaux suivis : visites, objectifs et inspections TA1 | FactPSSR |
| Detail_visites_PSSR | Détail des visites par commercial et compte | FactVisites |
| Devis_3_mois | Nombre, valeur et statut des devis | FactDevis |
| Carnet_CC | Montants livrés non facturés, disponibles à livrer et en commande fournisseur | FactCarnet |
| Exemple_pilotage | Exemple de restitution fourni comme référence | Non chargée comme table de calcul |

Le classeur source n'est pas stocké dans le dépôt public. Cela évite de publier les données commerciales du candidat.

### Pourquoi séparer les feuilles ?

Chaque feuille ne répond pas à la même question. Une vente représente une réalisation, un objectif représente une cible, un devis représente une opportunité et le carnet représente une situation de commandes à une date donnée.

Les fusionner directement dans une seule table pourrait répéter des montants ou attribuer une information au mauvais commercial. Il est donc préférable de conserver chaque sujet à son niveau de détail, puis de les relier au moyen de dimensions communes lorsque les correspondances sont fiables.

## 3. La configuration initiale de Power BI

Le projet est enregistré au format **Power BI Project (PBIP)**. Ce format sépare notamment :

- le **modèle sémantique**, qui contient les tables, les relations, les paramètres et les mesures ;
- le **rapport**, qui contient les pages, les graphiques, les cartes, les filtres et leur mise en forme.

Cette séparation facilite la maintenance et permet de suivre les modifications dans Git.

### 3.1 Paramètre du fichier source

Un paramètre Power Query nommé **pCheminSource** contient le chemin du classeur Excel.

Toutes les requêtes utilisent ce paramètre pour ouvrir le même fichier. Si le classeur change d'emplacement, il suffit donc de modifier le paramètre au lieu de corriger chaque requête.

**Dans Power BI Desktop :**

1. Ouvrir **Transformer les données**.
2. Dans l'éditeur Power Query, ouvrir **Gérer les paramètres**.
3. Sélectionner **pCheminSource**.
4. Remplacer la valeur par le chemin réel du classeur sur le poste.
5. Valider, puis actualiser les données.

Exemple de valeur attendue : C:\MonDossier\Donnees_candidat_PowerBI_2026-12-07.xlsx.

Le chemin actuellement enregistré dans le fichier PBIP est un chemin local de poste de travail. Il doit être adapté avant une actualisation sur une autre machine.

### 3.2 Importation et préparation avec Power Query

Power Query sert à lire les feuilles Excel, à donner des noms propres aux colonnes et à attribuer les bons types de données.

Les opérations observées dans les requêtes sont volontairement simples :

- ouvrir le classeur avec la fonction Excel.Workbook et le paramètre pCheminSource ;
- sélectionner la feuille concernée ;
- promouvoir la première ligne utile en en-têtes ;
- convertir les colonnes numériques, textuelles et dates avec une culture française (fr-FR) ;
- créer une date mensuelle à partir de l'année et du numéro du mois lorsque la feuille est mensuelle.

**Cas particulier — Detail_visites_PSSR :** cette feuille comporte cinq lignes de présentation avant les véritables en-têtes. La requête les retire avec Table.Skip(Donnees, 5), puis utilise la ligne suivante comme en-tête. Sans cette étape, Power BI interpréterait les lignes de titre comme des données.

Les transformations restent limitées à ce qui est nécessaire pour rendre les données exploitables. L'objectif n'est pas de remodeler artificiellement les fichiers.

## 4. Comment le modèle de données est organisé

Le modèle suit une architecture appelée **schéma en étoile**.

Une image simple permet de comprendre le principe :

- les **tables de faits** contiennent les événements ou montants à analyser ;
- les **tables de dimensions** sont les listes de référence qui servent à filtrer ces faits.

On peut comparer cela à un classeur : les tables de faits sont les feuilles qui contiennent les opérations, et les dimensions sont les index qui permettent de retrouver les opérations par mois, agence, client ou commercial.

### 4.1 Les six tables de faits

| Table | Rôle | Niveau de détail principal |
|---|---|---|
| FactVentes | Enregistre le CA HT et la marge | Année, mois, agence, service, client et commercial |
| FactObjectifs | Contient les objectifs de CA | Année, mois, agence, service, client et commercial |
| FactDevis | Suit les devis, leur nombre, leur valeur et leur statut | Période, agence, service, client, commercial et statut |
| FactCarnet | Suit les montants du carnet | Agence, service et client ; photographie à la date d'arrêté |
| FactPSSR | Suit les visites, objectifs de visites et inspections TA1 | Mois et commercial |
| FactVisites | Détaille les visites par compte | Mois, commercial et compte client |

Le point important est le **niveau de détail** de chaque table. Une ligne de FactVentes n'a pas la même signification qu'une ligne de FactPSSR. On ne doit donc pas les fusionner comme si elles décrivaient le même événement.

### 4.2 Les cinq dimensions

| Dimension | Rôle |
|---|---|
| DimMois | Filtrer les faits par mois et par année |
| DimAgence | Filtrer les faits concernés par agence |
| DimService | Filtrer les activités par service |
| DimClient | Filtrer les ventes, objectifs, devis et carnet par client |
| DimCommercial | Filtrer les ventes, objectifs, devis et suivis par commercial |

Les dimensions sont construites à partir des valeurs présentes dans les tables de faits, puis dédoublonnées. Par exemple, DimAgence rassemble les agences présentes dans les ventes, les objectifs, les devis et le carnet, puis conserve une seule occurrence de chaque agence.

DimMois est une table de calendrier mensuel qui couvre janvier 2025 à décembre 2026. Elle fournit une référence commune pour les analyses mensuelles.

DimCommercial ne conserve que les 14 codes « Commercial » numérotés. Les lignes Marketing, Non renseigné et les codes non qualifiés restent dans les tables de ventes et d'objectifs : elles continuent donc de participer aux totaux nationaux, même si elles ne sont pas présentées comme des commerciaux dans la comparaison des 14 portefeuilles.

### 4.3 Pourquoi certaines relations ne sont pas créées

Une relation n'est créée que si une correspondance fiable existe dans les données.

- **FactCarnet n'a pas de mois ni de commercial.** On ne lui attribue donc ni période ni responsable commercial fictif.
- **FactVisites contient un “Compte client” dont la correspondance avec les codes clients des autres feuilles n'est pas confirmée.** Il reste indépendant de DimClient.
- **FactPSSR et FactVisites** sont reliées au mois et au commercial, mais pas à l'agence ou au service lorsque ces informations ne sont pas présentes dans leurs données.
- Les tables de faits ne sont pas reliées directement entre elles. Les dimensions communes assurent les filtres là où les données le permettent.

Cette prudence évite les doubles comptages et les conclusions erronées.

## 5. Les mesures DAX : transformer les colonnes en indicateurs

Les mesures DAX sont les calculs utilisés par les cartes et les graphiques. Elles sont regroupées dans la table **Mesures** pour les retrouver facilement.

Quelques exemples importants :

| Mesure | Calcul simplifié | À quoi elle sert |
|---|---|---|
| CA HT | Somme du CA HT | Mesurer les ventes réalisées |
| Marge | Somme de la marge | Mesurer la marge réalisée |
| Budget CA | Somme des objectifs | Connaître la cible |
| Ecart Budget | CA HT - Budget CA | Mesurer l'avance ou le retard |
| Taux Réalisation | CA HT / Budget CA | Mesurer la part du budget atteinte |
| CA Jan-Nov 2026 | CA de janvier à novembre 2026 | Comparaison sur une période complète |
| Budget Jan-Nov 2026 | Budget de janvier à novembre 2026 | Cible sur la même période |
| Ecart Jan-Nov 2026 | CA janvier-novembre - budget janvier-novembre | Comparaison cohérente au budget |
| Evolution CA vs 2025 | (CA 2026 - CA 2025) / CA 2025, sur janvier-novembre | Mesurer l'évolution annuelle |
| Titre Constat | Texte construit selon le taux et l'écart | Afficher une conclusion dynamique |
| Couleur Ecart | Renvoie un code couleur selon le signe de l'écart | Colorer les résultats automatiquement |
| Couleur Evolution | Renvoie un code couleur selon le signe de l'évolution | Colorer l'évolution automatiquement |

Exemples de formules utilisées :

~~~dax
Ecart Jan-Nov 2026 =
    [CA Jan-Nov 2026] - [Budget Jan-Nov 2026]

Taux Réalisation Jan-Nov =
    DIVIDE([CA Jan-Nov 2026], [Budget Jan-Nov 2026])

Evolution CA vs 2025 =
    DIVIDE(
        [CA Jan-Nov 2026] - [CA 2025 Jan-Nov],
        [CA 2025 Jan-Nov]
    )
~~~

La fonction DIVIDE est utilisée pour éviter une erreur lorsque le dénominateur est vide ou égal à zéro.

Les mesures de titres, comme Titre Constat, Titre Tendance, Titre Agences et Titre Commerciaux, produisent des phrases à partir des résultats calculés. Le message s'adapte donc aux filtres et aux chiffres affichés.

## 6. La page 1 : « Résultats commerciaux »

### 6.1 L'histoire racontée par la page

La page suit un ordre volontaire :

1. **Le constat :** quel est le niveau de réalisation du budget ?
2. **Les indicateurs :** combien a-t-on réalisé et quel est l'écart ?
3. **La tendance :** comment le CA évolue-t-il dans le temps ?
4. **Les agences :** où se situent les écarts les plus importants ?
5. **Les commerciaux :** quels portefeuilles sont les plus éloignés de leur objectif ?

Le lecteur commence par la situation générale, puis descend progressivement vers les éléments qui expliquent cette situation. C'est le principe du storytelling : chaque visuel répond à une question et prépare la lecture du suivant.

### 6.2 Format et organisation

La page est configurée en **16:9, 1920 × 1080 pixels**, avec l'option d'affichage « Fit to page ».

Le fond général est gris très clair. Les visuels utilisent des fonds blancs, sans bordures ni ombres marquées. Les marges et espacements sont réguliers afin de séparer les blocs sans ajouter de décoration inutile.

En haut se trouvent le titre, le rappel des périodes et les filtres Agence et Commercial. Le constat dynamique et les cartes KPI viennent ensuite. Le graphique de tendance occupe la largeur centrale. Les comparaisons par agence et par commercial sont placées dans la partie basse.

### 6.3 Les visuels, un par un

| Visuel | Type Power BI | Question à laquelle il répond |
|---|---|---|
| Titre | Zone de texte | Quelle page consulte-t-on ? |
| Sous-titre | Zone de texte | Quelles périodes et unités sont utilisées ? |
| Constat | Carte avec texte dynamique | Quel est le message principal sur le budget ? |
| Filtre Agence | Segment (liste déroulante) | Quelle agence veut-on analyser ? |
| Filtre Commercial | Segment (liste déroulante) | Quel portefeuille veut-on isoler ? |
| CA réalisé | Carte KPI | Quel CA a été réalisé de janvier à novembre 2026 ? |
| Budget | Carte KPI | Quel était le budget sur la même période ? |
| Écart au budget | Carte KPI | Quel est le montant de l'avance ou du retard ? |
| Taux de réalisation | Carte KPI | Quelle part du budget a été atteinte ? |
| CA cumulé au 07/12 | Carte KPI | Quel est le CA cumulé jusqu'au 7 décembre ? |
| Évolution du CA vs 2025 | Carte KPI | Le CA progresse-t-il ou recule-t-il sur la période comparable ? |
| Tendance mensuelle | Graphique en courbes | Comment le CA se comporte-t-il mois après mois ? |
| Performance des agences | Tableau | Quelles agences sont en avance ou en retard ? |
| Performance des commerciaux | Barres horizontales | Quels portefeuilles présentent les écarts les plus importants ? |

#### Les cartes KPI

Les cartes donnent les chiffres clés sans obliger le lecteur à parcourir les tableaux.

- Le CA et le budget sont présentés en milliards de FCFA pour faciliter la lecture.
- L'écart est calculé comme CA moins budget : un résultat négatif signifie que le CA est inférieur à la cible.
- Le taux de réalisation correspond au CA divisé par le budget.
- L'évolution compare janvier-novembre 2026 à janvier-novembre 2025.
- Le CA cumulé au 7 décembre est séparé des comparaisons janvier-novembre, car décembre n'est pas terminé.

#### Le graphique de tendance

Le graphique en courbes doit permettre de comparer les mois et de repérer les changements de rythme.

Les séries prévues dans le visuel sont :
- CA 2026 : bleu foncé ;
- CA 2025 : gris ;
- budget 2026 : gris foncé, avec une ligne en pointillés.

La légende est placée en haut et l'axe vertical est affiché en milliards de FCFA pour éviter une suite de grands nombres difficiles à lire.

**Contrôle technique à effectuer :** le fichier du visuel référence actuellement les mesures génériques CA HT et Budget CA, ainsi que CA 2025 Jan-Nov. Les deux premières mesures ne limitent pas elles-mêmes le calcul à 2026. Il faut donc vérifier dans Power BI Desktop que le graphique ne cumule pas plusieurs années. Si aucune restriction 2026 n'est appliquée au visuel, remplacer ces séries par des mesures explicitement limitées à 2026 (et au budget 2026), puis vérifier que janvier-novembre est comparable des deux côtés. Ne pas considérer le graphique comme validé avant ce contrôle.

#### Le tableau des agences

Le tableau présente, pour chaque agence, le CA réalisé, le budget, l'écart et le taux de réalisation. Il est trié du plus fort déficit au plus fort dépassement. Cela place les sujets à examiner en premier.

#### Le graphique des commerciaux

Le graphique en barres horizontales compare l'écart au budget des 14 commerciaux numérotés. Il est trié du plus fort déficit au plus fort dépassement.

Les groupes sans commercial numéroté ne sont pas affichés comme des portefeuilles individuels dans ce graphique. Ils restent toutefois inclus dans les totaux nationaux. Cette distinction évite de confondre une catégorie d'affectation avec un commercial.

## 7. La palette de couleurs et sa logique

Les couleurs ne sont pas choisies au hasard. Elles ont chacune une fonction et restent identiques d'un visuel à l'autre.

| Code hexadécimal | Nom courant | Utilisation |
|---|---|---|
| #F5F6F8 | Gris très clair | Fond général de la page |
| #FFFFFF | Blanc | Fond des cartes et des visuels |
| #111827 | Anthracite | Titres et valeurs principales |
| #4B5563 | Gris foncé | Sous-titres, libellés et informations secondaires |
| #1F4E79 | Bleu foncé | Série de CA 2026 |
| #9AA5B1 | Gris bleuté | Série de CA 2025 |
| #C62828 | Rouge | Écart ou évolution négative |
| #2E7D32 | Vert | Écart ou évolution positive |
| #6B7280 | Gris neutre | Valeur absente ou non interprétable |

Le rouge et le vert sont réservés aux indicateurs dont le signe porte un sens métier. Le bleu et les gris servent à distinguer les séries sans donner une impression de performance positive ou négative.

### 7.1 Comment la couleur change automatiquement

Deux mesures DAX renvoient un code hexadécimal :

~~~dax
Couleur Ecart =
VAR _e = [Ecart Jan-Nov 2026]
RETURN
    IF(
        ISBLANK(_e), "#6B7280",
        IF(_e < 0, "#C62828", "#2E7D32")
    )

Couleur Evolution =
VAR _e = [Evolution CA vs 2025]
RETURN
    IF(
        ISBLANK(_e), "#6B7280",
        IF(_e < 0, "#C62828", "#2E7D32")
    )
~~~

La règle est simple :
- valeur inférieure à zéro : rouge ;
- valeur supérieure ou égale à zéro : vert ;
- valeur vide : gris neutre.

Cela permet à Power BI de choisir la couleur selon le résultat, au lieu de colorer manuellement chaque agence ou chaque commercial.

### 7.2 Configurer cette règle dans Power BI Desktop

Pour appliquer une mesure de couleur à une carte ou à un tableau :

1. Sélectionner le visuel.
2. Ouvrir le volet **Format du visuel**.
3. Repérer la propriété de couleur concernée : couleur de la valeur, couleur de police ou couleur des données selon le visuel.
4. Cliquer sur le bouton **fx** à côté de cette propriété.
5. Choisir **Format par : Valeur de champ** (Field value).
6. Dans **Champ sur lequel baser**, sélectionner la mesure Couleur Ecart ou Couleur Evolution.
7. Valider.

Pour un tableau, appliquer la règle uniquement aux colonnes qui portent un sens de performance, par exemple Écart et Taux de réalisation. Les libellés d'agence et les autres montants restent neutres.

Pour les séries du graphique de tendance, utiliser les couleurs fixes définies par série dans **Couleurs des données**. La ligne du budget peut être configurée en pointillés dans les options de style de ligne.

**À retenir :** la mesure DAX ne colore pas le visuel toute seule. Elle fournit le code couleur ; il faut ensuite relier cette mesure à la propriété de couleur via le bouton **fx**.

### 7.3 Autres réglages de présentation

Les réglages visibles dans les définitions des visuels utilisent notamment :

- cartes KPI : valeur principale autour de 26 pt ;
- titres des visuels : autour de 13 pt, en gras ;
- sous-titres : autour de 10 pt ;
- titres de page : 22 pt ;
- texte du constat : autour de 15 pt ;
- fond blanc opaque pour les cartes ;
- bordures et ombres désactivées ;
- filtres Agence et Commercial sous forme de listes déroulantes, avec sélection multiple autorisée.

Les tailles peuvent être ajustées dans Desktop si le rendu réel nécessite une adaptation. La priorité reste la lisibilité à l'écran.

## 8. Les périodes : une précaution essentielle

Les données ne couvrent pas toutes des périodes identiques. Les périodes sont donc explicitement séparées :

| Analyse | Période | Pourquoi ? |
|---|---|---|
| CA et budget de comparaison | Janvier à novembre 2026 | Onze mois complets |
| Évolution annuelle | Janvier à novembre 2026 vs janvier à novembre 2025 | Comparaison à période identique |
| CA cumulé | Du début d'année au 7 décembre 2026 | Montrer la situation la plus récente disponible |
| Carnet | Date d'arrêté du fichier | Le carnet est une photographie, pas une série mensuelle |

Décembre 2026 est partiel au 7 décembre. Il ne faut donc pas comparer ce mois incomplet à un mois de décembre terminé, ni le mélanger à une comparaison janvier-novembre.

## 9. Notes techniques et contrôles à effectuer

Cette partie est destinée à la personne qui maintient le rapport.

### 9.1 Vérifier le chemin source

Le paramètre pCheminSource doit pointer vers le classeur Excel disponible sur le poste. Un chemin local différent provoquera une erreur d'actualisation.

### 9.2 Vérifier la cohérence du PBIP

Dans l'état du dépôt analysé, model.tmdl contient encore des références à d'anciennes tables de préparation (Ventes, Objectifs, KPI_PSSR, Source_..., etc.) alors que les fichiers TMDL correspondants ne figurent plus dans l'arborescence actuelle. Il faut ouvrir le PBIP dans Power BI Desktop et vérifier que le modèle se charge sans erreur. Si ces références sont réellement orphelines, les nettoyer proprement avant de considérer le modèle comme finalisé.

### 9.3 Vérifier les relations de dates

Le modèle utilise DimMois, mais le fichier contient également des relations vers des tables automatiques LocalDateTable générées par Power BI. Il faut vérifier dans la vue Modèle que les relations actives et les hiérarchies de dates ne créent pas de chemin de filtre ambigu ou redondant. Ne supprimer ces relations qu'après vérification dans Desktop.

### 9.4 Vérifier les mesures de la tendance mensuelle

Comme indiqué plus haut, contrôler le contexte année des mesures CA HT et Budget CA utilisées par le graphique. Une mesure générique additionne toutes les années présentes si aucun filtre ne la limite. Préférer des mesures explicitement définies pour 2026 lorsque le graphique compare 2026 à 2025.

### 9.5 Vérifier les interactions des filtres

Tester les segments Agence et Commercial sur chaque visuel. Vérifier en particulier que les totaux nationaux incluent toujours les groupes d'affectation non numérotés et que le graphique des commerciaux n'affiche que les 14 commerciaux prévus.

### 9.6 Vérifier les résultats dans Power BI Desktop

Les fichiers PBIP décrivent la structure du modèle et du rapport, mais une lecture du JSON ne remplace pas un test d'actualisation et d'interaction dans Power BI Desktop.

Avant livraison :
- ouvrir le fichier test.pbip ;
- renseigner pCheminSource ;
- actualiser les données ;
- vérifier les relations et les mesures ;
- contrôler les totaux avec le classeur source ;
- tester les segments et les interactions ;
- vérifier l'affichage de la page en mode 16:9.

## 10. Comment présenter le travail à l'oral

Une explication simple possible :

> « Je suis parti des questions que le responsable commercial doit se poser : est-ce que les ventes atteignent le budget, où se trouvent les écarts et quels clients nécessitent une action ? J'ai commencé par séparer les données selon leur rôle : ventes, objectifs, devis, carnet et activité terrain. J'ai ensuite construit un modèle en étoile, avec des tables de faits pour conserver les opérations et des dimensions communes pour les analyser par période, agence, client ou commercial. J'ai gardé les tables à leur niveau de détail d'origine pour éviter les doubles comptages et je n'ai créé que les relations justifiées par les données. Enfin, j'ai construit la première page dans un ordre de lecture progressif : constat global, indicateurs clés, tendance mensuelle, comparaison des agences puis des portefeuilles commerciaux. Les couleurs servent à repérer rapidement les écarts positifs et négatifs, et les périodes sont séparées pour ne pas comparer un mois incomplet à une période complète. »

---

**Périmètre de cette documentation :** le modèle sémantique et la page 1 « Résultats commerciaux » tels qu'ils apparaissent dans les fichiers PBIP du dépôt. La page 2 et les validations finales dans Power BI Desktop ne sont pas couvertes ici.
