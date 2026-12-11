# Tractafric — modèle décisionnel

Objectif : comprendre l'écart au budget, identifier les portefeuilles prioritaires et décider des actions clients.

Le modèle sépare les activités : ventes, objectifs, devis, carnet, KPI PSSR et détail des visites. Les dimensions partagées filtrent les tables de faits. Aucune table de faits n'est reliée directement à une autre.

Source : le classeur Excel reste à fournir localement à Power BI. Le paramètre `pCheminSource` devra pointer vers `Donnees_candidat_PowerBI_2026-12-07.xlsx`.

Règles :
- cumul annuel au 7 décembre 2026 ; décembre partiel ;
- comparaison CA/budget et 2025 sur janvier-novembre ;
- performance commerciale et clôture des devis sur novembre ;
- carnet à la date d'arrêté ;
- devis par statut sur toute la période extraite.
