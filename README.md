# Wilfried YA | IA appliquée, logiciels métier et analyse de données

Je développe des assistants IA, des applications de données et des logiciels métier. Mon travail va de la règle de calcul ou du parcours utilisateur jusqu’au logiciel que l’on peut essayer. En IA, je travaille sur le **RAG**, l’**orchestration** de modèles et d’outils, et la vérification des réponses. Côté données, je conçois des chaînes d’import et de transformation, des indicateurs SQL et des restitutions dans Power BI ou dans l’application.

[Galerie des 23 réalisations](galerie/README.md) · [IA documentaire et orchestration](#ia-documentaire-et-orchestration) · [Études de cas BI](#quatre-études-de-cas) · [Contact](#travaillons-ensemble)

Dans BI Copilot Studio, une question métier devient une requête que l’analyste peut examiner. Dans WYN Analytics, un traitement de données devient un pipeline versionné et du code Pandas. Dans Parycy, un fichier de ventes alimente des indicateurs qu’un commerçant peut comparer et comprendre. [BI Copilot Studio](galerie/README.md#bi-copilot-studio) · [WYN Analytics](galerie/README.md#wyn-analytics) · [Parycy](galerie/README.md#parycy)

## Les projets en images

### WYN Analytics | Comparer les ventes par région

Le graphique est l’aboutissement d’un traitement. En amont, WYN Analytics permet de contrôler les colonnes, d’enregistrer chaque transformation et de rejouer le pipeline lorsqu’un nouveau fichier de ventes arrive. Le pipeline versionné peut aussi produire le code Python Pandas correspondant. [Lire la fiche WYN Analytics](galerie/README.md#wyn-analytics)

[![WYN Analytics avec le graphique de chiffre d’affaires par région et ses réglages](galerie/captures/analytics.webp)](galerie/captures/analytics.webp?raw=1)

### WYNPDF | Contrôler un tableau avant de l’exporter

Pour reprendre dans Excel un tableau reçu en PDF, j’ai prévu un contrôle des cellules détectées. L’utilisateur peut les examiner et les corriger dans la grille avant l’export. C’est l’un des parcours de cet atelier Windows qui réunit aussi lecture, annotation, réorganisation des pages et reconnaissance de texte. [Lire la fiche WYNPDF](galerie/README.md#wynpdf)

[![Prévisualisation des cellules détectées pendant un export vers Excel dans WYNPDF](galerie/captures/pdf.webp)](galerie/captures/pdf.webp?raw=1)

### Wyn Video | Vérifier un plan dans le montage

Avec Wyn Video, je développe un éditeur local où les coupes, les titres et les pistes sonores restent modifiables dans le projet. L’aperçu et le rendu permettent de vérifier qu’une transition, un sous-titre ou un son arrivent au moment prévu. La séquence présentée vient du montage pilote de mon court-métrage. [Lire la fiche Wyn Video](galerie/README.md#wyn-video)

[![Wyn Video avec un plan du Gardien de l’Étoile Magique dans le moniteur et les pistes de montage en dessous](galerie/captures/video.webp)](galerie/captures/video.webp?raw=1)

### Parcourir les 23 réalisations

- **IA, données et automatisation** · [BI Copilot Studio](galerie/README.md#bi-copilot-studio) · [WYN DevHub](galerie/README.md#wyn-devhub) · [WYN Analytics](galerie/README.md#wyn-analytics) · [WYN Prospect](galerie/README.md#wyn-prospect)
- **Commerce et gestion** · [Parycy](galerie/README.md#parycy) · [Veltiko Studio](galerie/README.md#veltiko-studio) · [CashPilot](galerie/README.md#cashpilot) · [RelancePro](galerie/README.md#relancepro) · [WYN Copilote](galerie/README.md#wyn-copilote) · [WYN Cockpit](galerie/README.md#wyn-cockpit) · [CIVOREA](galerie/README.md#civorea) · [WYN Group](galerie/README.md#wyn-group)
- **Vie quotidienne** · [Quotileo](galerie/README.md#quotileo) · [Toutipres](galerie/README.md#toutipres) · [Roue interactive des émotions](galerie/README.md#roue-interactive-des-émotions)
- **Documents, vidéo et outils du poste** · [WYNPDF](galerie/README.md#wynpdf) · [Wyn Video](galerie/README.md#wyn-video) · [WYN Vault](galerie/README.md#wyn-vault) · [Espace ordinateur](galerie/README.md#espace-ordinateur)
- **Jeux, apprentissage et animation** · [Mon Premier PC](galerie/README.md#mon-premier-pc) · [L’Atlas des lucioles](galerie/README.md#latlas-des-lucioles) · [Rallye Panache](galerie/README.md#rallye-panache) · [Le Gardien de l’Étoile Magique](galerie/README.md#le-gardien-de-létoile-magique)

## IA documentaire et orchestration

Pour concevoir un assistant, je pars des éléments dont il a besoin pour répondre. Une question sur un document appelle une recherche de passages. Une question sur des ventes appelle une requête sur les données. Le **RAG** (génération augmentée par la recherche) apporte le contexte documentaire. L’**orchestration** enchaîne les étapes en fonction de la question, puis rattache la réponse à sa source ou demande une précision si elle manque.

Ces choix se retrouvent dans mes projets. **BI Copilot Studio** sépare la traduction de la question, la connexion à la source, l’exécution et la lecture du résultat. **Parycy** explique les signaux déjà calculés pour une boutique. **WYN DevHub** donne à l’utilisateur la maîtrise du périmètre de lecture et des changements proposés par les assistants de développement. [BI Copilot Studio](galerie/README.md#bi-copilot-studio) · [Parycy](galerie/README.md#parycy) · [WYN DevHub](galerie/README.md#wyn-devhub)

```mermaid
flowchart LR
    Q["Question métier"] --> R["Recherche dans les documents"]
    R --> S{"Source suffisante ?"}
    S -->|Oui| A["Réponse avec sa source"]
    S -->|Non| P["Demande de précision"]
```

Prenons une question que pourrait poser le lecteur de mon étude sur les radars fixes en France. **« D’où vient la commune affichée sur cette carte ? »** Voici la réponse qu’un assistant documentaire devrait pouvoir justifier avec le script d’enrichissement.

> Le fichier d'origine donne les coordonnées du radar. Pour construire la carte, j'ai associé chaque radar à la commune dont le centre est le plus proche selon le calcul du script SQL. Près d'une limite communale, ce rattachement peut différer de la commune administrative réelle.

Le lecteur peut vérifier la règle directement dans le [script d'enrichissement géographique](projects/Analyse_des_radars_en_France/2_sql/04_enrichissement_geographique.sql) et en voir l'application dans la [vue territoriale](projects/Analyse_des_radars_en_France/5_images/3-Analyse_territoriale.png).

## Parycy

Dans Parycy, j’ai relié l’import d’un fichier de ventes au suivi du chiffre d’affaires, des commandes et du panier moyen. Le tableau de bord aide à examiner les écarts entre périodes et entre canaux. Le copilote métier peut expliquer un signal calculé sur la période choisie, et les rapports permettent de reprendre les résultats. [Lire la fiche Parycy](galerie/README.md#parycy) · [Découvrir Parycy](https://www.parycy.fr/) · [Parcourir les écrans sur WYN Group](https://www.wyngroup.fr/logiciels/parycy)

[![Démonstration interactive de Parycy sur ordinateur](galerie/captures/parycy.webp)](galerie/captures/parycy.webp?raw=1)

## Quatre études de cas

### BoutiqueFR | Quelles ventes font le chiffre d'affaires ?

Sur une boutique fictive, j’ai commencé par contrôler en SQL les doublons, les clés orphelines et les incohérences financières. J’ai ensuite construit un modèle en étoile avec des tables de faits distinctes pour les ventes, les paiements, les expéditions et le stock. Les dimensions communes permettent de passer de la synthèse commerciale au détail des produits, des clients ou des livraisons. [Explorer le projet](projects/BoutiqueFR_Analytics/) · [Lire les requêtes de calcul des indicateurs](projects/BoutiqueFR_Analytics/2_sql/04_requetes_kpi.sql)

[![Tableau de bord Power BI de BoutiqueFR présentant la synthèse commerciale](projects/BoutiqueFR_Analytics/5_images/02-Vue_d_ensemble_commerciale.png)](projects/BoutiqueFR_Analytics/5_images/02-Vue_d_ensemble_commerciale.png)

### OpenMedic | Comment évolue la consommation d'antibiotiques en France ?

J’ai préparé six années de données de l’Assurance Maladie avec Python et Pandas. Le notebook documente le filtrage des antibiotiques, le traitement des valeurs manquantes et la construction du fichier d’analyse. Les visualisations permettent de comparer la trajectoire de chaque classe entre 2019 et 2024 et de repérer les années qui demandent un examen plus détaillé. [Explorer le projet](projects/openmedic/) · [Ouvrir le notebook de préparation](projects/openmedic/01_exploration_nettoyage_OPEN_MEDIC_2019_2024.ipynb)

[![Vue globale du rapport OpenMedic sur les antibiotiques en France](projects/openmedic/Images/Vision_globale.png)](projects/openmedic/Images/Vision_globale.png)

### Centre d'appels | Quand le service atteint-il ses objectifs ?

Pour un directeur régional, j’ai conçu un rapport Power BI qui relie l’activité du service, les revenus et la performance des équipes. Après la préparation dans Power Query, le modèle relationnel et les mesures DAX permettent d’examiner ensemble le volume traité et le temps d’attente. Le lecteur part de la synthèse et peut isoler un site, un manager ou un type d’appel pour approfondir l’écart. [Explorer le projet](projects/Call_Center_Performance_Analysis/) · [Voir le tableau de bord du service client](projects/Call_Center_Performance_Analysis/Images/Vision_globale_du_service_client.png)

[![Vue globale du service client dans le rapport Power BI](projects/Call_Center_Performance_Analysis/Images/Vision_globale_du_service_client.png)](projects/Call_Center_Performance_Analysis/Images/Vision_globale_du_service_client.png)

### Radars fixes | Quels territoires sont les plus équipés ?

J’ai enrichi les coordonnées des radars en SQL pour permettre une comparaison par territoire. La jointure répète la population du département sur chaque ligne de radar. J’ai donc écrit une mesure DAX qui compte cette population une seule fois par département avant de calculer le ratio. Le lecteur peut ainsi comparer les volumes bruts et les effectifs rapportés à la population. [Explorer le projet](projects/Analyse_des_radars_en_France/) · [Voir l’analyse territoriale](projects/Analyse_des_radars_en_France/5_images/3-Analyse_territoriale.png)

[![Analyse territoriale des radars fixes par département](projects/Analyse_des_radars_en_France/5_images/3-Analyse_territoriale.png)](projects/Analyse_des_radars_en_France/5_images/3-Analyse_territoriale.png)

**Accès par outil** · [SQL](sql/) · [Python](python/) · [Power BI](powerbi/)

## Travaillons ensemble

Vous recrutez sur un poste à la croisée de l'IA et de la data, ou vous portez un projet d'assistant documentaire ou de pilotage métier ? Dites-moi ce que votre équipe cherche à comprendre, quelles données elle utilise et ce qu'elle voudrait pouvoir décider.

[Me contacter sur LinkedIn](https://www.linkedin.com/in/wilfriedya) · [Me contacter via WYN Group](https://www.wyngroup.fr/contact) · [Découvrir WYN Group](https://www.wyngroup.fr/)
