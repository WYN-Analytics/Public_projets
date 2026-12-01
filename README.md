# Wilfried YA | IA appliquée, logiciels métier et analyse de données

Je conçois des assistants qui répondent à partir des documents d'une équipe et des outils qui l'aident à comprendre ses chiffres. J'aime pouvoir montrer d'où vient une réponse, qu'elle s'appuie sur un passage de documentation, une requête SQL ou un indicateur Power BI.

[Galerie des 23 réalisations](galerie/README.md) · [IA documentaire et orchestration](#ia-documentaire-et-orchestration) · [Études de cas BI](#quatre-études-de-cas) · [Contact](#travaillons-ensemble)

## Les projets en images

### WYN Analytics | Comparer les ventes par région

À partir du fichier de ventes, je choisis la région et le chiffre d’affaires dans le constructeur de graphiques. Les réglages, le nombre de lignes et le graphique restent visibles ensemble.

[![WYN Analytics avec le graphique de chiffre d’affaires par région et ses réglages](galerie/captures/analytics.webp)](galerie/captures/analytics.webp?raw=1)

### WYNPDF | Travailler sur un rapport ouvert

Le rapport de ventes reste à l’écran pendant que je parcours les outils de modification, d’export et de fusion. [Voir aussi le document en mode lecture](galerie/captures/pdf-document.webp?raw=1)

[![Rapport de ventes ouvert dans WYNPDF avec le panneau Tous les outils](galerie/captures/pdf.webp)](galerie/captures/pdf.webp?raw=1)

### Wyn Video | Vérifier un plan dans le montage

L’aperçu montre le plan à la position du curseur. Les pistes en dessous permettent de situer l’image, les sous-titres et le son dans la séquence.

[![Wyn Video avec un plan du Gardien de l’Étoile Magique dans le moniteur et les pistes de montage en dessous](galerie/captures/video.webp)](galerie/captures/video.webp?raw=1)

### Parcourir les 23 réalisations

- **IA, données et automatisation** · [BI Copilot Studio](galerie/README.md#bi-copilot-studio) · [WYN DevHub](galerie/README.md#wyn-devhub) · [WYN Analytics](galerie/README.md#wyn-analytics) · [WYN Prospect](galerie/README.md#wyn-prospect)
- **Commerce et gestion** · [Parycy](galerie/README.md#parycy) · [Veltiko Studio](galerie/README.md#veltiko-studio) · [CashPilot](galerie/README.md#cashpilot) · [RelancePro](galerie/README.md#relancepro) · [WYN Copilote](galerie/README.md#wyn-copilote) · [WYN Cockpit](galerie/README.md#wyn-cockpit) · [CIVOREA](galerie/README.md#civorea) · [WYN Group](galerie/README.md#wyn-group)
- **Vie quotidienne** · [Quotileo](galerie/README.md#quotileo) · [Toutipres](galerie/README.md#toutipres) · [Roue interactive des émotions](galerie/README.md#roue-interactive-des-émotions)
- **Documents, vidéo et outils du poste** · [WYNPDF](galerie/README.md#wynpdf) · [Wyn Video](galerie/README.md#wyn-video) · [WYN Vault](galerie/README.md#wyn-vault) · [Espace ordinateur](galerie/README.md#espace-ordinateur)
- **Jeux, apprentissage et animation** · [Mon Premier PC](galerie/README.md#mon-premier-pc) · [L’Atlas des lucioles](galerie/README.md#latlas-des-lucioles) · [Rallye Panache](galerie/README.md#rallye-panache) · [Le Gardien de l’Étoile Magique](galerie/README.md#le-gardien-de-létoile-magique)

## IA documentaire et orchestration

**« D'où vient la commune affichée sur cette carte ? »** Une question aussi simple oblige un assistant à retrouver une règle de calcul, à l'expliquer et à en préciser la limite. C'est le type de problème que je traite avec le **RAG** (génération augmentée par la recherche) et l'**orchestration**. Je relie la recherche documentaire, la lecture des sources et la rédaction d'une réponse vérifiable.

```mermaid
flowchart LR
    Q["Question métier"] --> R["Recherche dans les documents"]
    R --> S{"Source suffisante ?"}
    S -->|Oui| A["Réponse avec sa source"]
    S -->|Non| P["Demande de précision"]
```

**Exemple de réponse attendue** dans mon étude sur les radars fixes en France.

> Le fichier d'origine donne les coordonnées du radar. Pour construire la carte, j'ai associé chaque radar à la commune dont le centre est le plus proche selon le calcul du script SQL. Près d'une limite communale, ce rattachement peut différer de la commune administrative réelle.

Le lecteur peut vérifier la règle directement dans le [script d'enrichissement géographique](projects/Analyse_des_radars_en_France/2_sql/04_enrichissement_geographique.sql) et en voir l'application dans la [vue territoriale](projects/Analyse_des_radars_en_France/5_images/3-Analyse_territoriale.png).

## Parycy

**Du fichier de ventes au tableau de bord.** Parycy permet à un commerçant d'importer un fichier CSV ou Excel, de suivre son chiffre d'affaires, ses commandes et son panier moyen, puis de retrouver ses rapports au même endroit. [Découvrir Parycy](https://www.parycy.fr/) · [Parcourir les écrans sur WYN Group](https://www.wyngroup.fr/logiciels/parycy)

[![Démonstration interactive de Parycy sur ordinateur](galerie/captures/parycy.webp)](galerie/captures/parycy.webp?raw=1)

## Quatre études de cas

### BoutiqueFR | Quelles ventes font le chiffre d'affaires ?

Sur une boutique fictive, j'ai relié les commandes, les paiements et les stocks dans un modèle décisionnel. La synthèse commerciale permet de partir du chiffre d'affaires et du panier moyen, puis d'examiner les produits qui contribuent aux ventes. [Explorer le projet](projects/BoutiqueFR_Analytics/) · [Lire les requêtes de calcul des indicateurs](projects/BoutiqueFR_Analytics/2_sql/04_requetes_kpi.sql)

[![Tableau de bord Power BI de BoutiqueFR présentant la synthèse commerciale](projects/BoutiqueFR_Analytics/5_images/02-Vue_d_ensemble_commerciale.png)](projects/BoutiqueFR_Analytics/5_images/02-Vue_d_ensemble_commerciale.png)

### OpenMedic | Comment évolue la consommation d'antibiotiques en France ?

J'ai préparé six années de données de l'Assurance Maladie dans Python pour comparer les classes d'antibiotiques de 2019 à 2024. Le notebook permet de suivre la préparation et de retrouver les données derrière les graphiques. [Explorer le projet](projects/openmedic/) · [Ouvrir le notebook de préparation](projects/openmedic/01_exploration_nettoyage_OPEN_MEDIC_2019_2024.ipynb)

[![Vue globale du rapport OpenMedic sur les antibiotiques en France](projects/openmedic/Images/Vision_globale.png)](projects/openmedic/Images/Vision_globale.png)

### Centre d'appels | Quand le service atteint-il ses objectifs ?

Pour un directeur régional, j'ai construit un rapport Power BI qui rapproche volume d'appels, temps d'attente et niveau de service. Les mesures DAX et les filtres permettent de comparer les sites et les équipes, puis d'approfondir un écart. [Explorer le projet](projects/Call_Center_Performance_Analysis/) · [Voir le tableau de bord du service client](projects/Call_Center_Performance_Analysis/Images/Vision_globale_du_service_client.png)

[![Vue globale du service client dans le rapport Power BI](projects/Call_Center_Performance_Analysis/Images/Vision_globale_du_service_client.png)](projects/Call_Center_Performance_Analysis/Images/Vision_globale_du_service_client.png)

### Radars fixes | Quels territoires sont les plus équipés ?

Un département très peuplé peut compter beaucoup de radars. J'ai enrichi les coordonnées en SQL et rapporté les effectifs à la population pour que le lecteur puisse comparer les territoires selon les deux critères. [Explorer le projet](projects/Analyse_des_radars_en_France/) · [Voir l'analyse territoriale](projects/Analyse_des_radars_en_France/5_images/3-Analyse_territoriale.png)

[![Analyse territoriale des radars fixes par département](projects/Analyse_des_radars_en_France/5_images/3-Analyse_territoriale.png)](projects/Analyse_des_radars_en_France/5_images/3-Analyse_territoriale.png)

**Accès par outil** · [SQL](sql/) · [Python](python/) · [Power BI](powerbi/)

## Travaillons ensemble

Vous recrutez sur un poste à la croisée de l'IA et de la data, ou vous portez un projet d'assistant documentaire ou de pilotage métier ? Dites-moi ce que votre équipe cherche à comprendre, quelles données elle utilise et ce qu'elle voudrait pouvoir décider.

[Me contacter sur LinkedIn](https://www.linkedin.com/in/wilfriedya) · [Me contacter via WYN Group](https://www.wyngroup.fr/contact) · [Découvrir WYN Group](https://www.wyngroup.fr/)
