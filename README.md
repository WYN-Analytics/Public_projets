# Wilfried YA | IA appliquée, logiciels métier et analyse de données

Je conçois et développe des **assistants IA, des chaînes de traitement de données et des logiciels métier**. Je prends en charge le parcours complet, de la modélisation des données et des règles métier à l’interface. Une équipe peut ainsi interroger ses données, vérifier l’origine d’une réponse et retrouver le calcul qui a produit un indicateur.

- **IA appliquée et orchestration.** Je conçois des assistants RAG qui s’appuient sur les documents sources. Dans BI Copilot Studio, j’orchestre le passage d’une question métier à une requête SQL ou DAX, son exécution via le connecteur adapté et la lecture du résultat. [Voir BI Copilot Studio](#bi-copilot-studio)
- **Data engineering et BI.** Dans WYN Analytics, j’ai conçu des pipelines de transformation versionnés qui génèrent du code Python Pandas et peuvent être rejoués sur de nouveaux fichiers. Mes études Power BI montrent également mon travail sur la qualité des données, la modélisation SQL et les mesures DAX. [Voir WYN Analytics](#wyn-analytics) · [Voir mes études BI](#quatre-études-de-cas)
- **Logiciels métier.** Avec Parycy, j’ai construit un SaaS qui relie le contrôle des imports Excel et CSV au suivi du chiffre d’affaires et de la rentabilité par boutique. Le commerçant peut partir de ses fichiers de ventes, comparer ses canaux et retrouver les résultats dans ses rapports. [Voir Parycy](#parycy)

[Sites en ligne](#sites-et-applications-en-ligne) · [Mes projets](#mes-projets) · [IA documentaire et orchestration](#ia-documentaire-et-orchestration) · [Études de cas BI](#quatre-études-de-cas) · [Contact](#travaillons-ensemble)

## Sites et applications en ligne

- **Parycy** - Analyse des ventes et de la rentabilité pour les commerces. [Visiter le site officiel](https://www.parycy.fr/)
- **Veltiko Studio** - Caisse web, catalogue et gestion des stocks pour boutiques et bars. [Ouvrir l’application](https://veltiko.wyngroup.fr/)
- **Toutipres** - Outils de recherche locale et services du quotidien. [Utiliser Toutipres](https://www.toutipres.fr/)
- **Roue interactive des émotions** - Explorer les émotions dans le navigateur. [Essayer la roue](https://willya336.github.io/Gestion_des_emotions/)
- **WYN Group** - Présentation de mes prestations et logiciels, dont CashPilot et RelancePro. [Visiter WYN Group](https://www.wyngroup.fr/) · [Fiche CashPilot](https://www.wyngroup.fr/logiciels/cashpilot) · [Fiche RelancePro](https://www.wyngroup.fr/logiciels/relancepro)

## Mes projets

Les 23 logiciels et créations sont présentés ci-dessous. Les [quatre études de cas BI](#quatre-études-de-cas) donnent aussi accès aux rapports et au code public.

- **[IA, données et automatisation](#ia-données-et-automatisation)**  [BI Copilot Studio](#bi-copilot-studio) · [WYN DevHub](#wyn-devhub) · [WYN App Publisher](#wyn-app-publisher) · [WYN Analytics](#wyn-analytics) · [WYN Prospect](#wyn-prospect)
- **[Commerce et gestion](#commerce-et-gestion)**  [Parycy](#parycy) · [Veltiko Studio](#veltiko-studio) · [CashPilot](#cashpilot) · [RelancePro](#relancepro) · [WYN Copilote](#wyn-copilote) · [WYN Cockpit](#wyn-cockpit) · [CIVOREA](#civorea) · [WYN Group](#wyn-group)
- **[Vie quotidienne](#vie-quotidienne)**  [Quotileo](#quotileo) · [Toutipres](#toutipres) · [Roue interactive des émotions](#roue-interactive-des-émotions)
- **[Documents, vidéo et outils du poste](#documents-vidéo-et-outils-du-poste)**  [WYNPDF](#wynpdf) · [Wyn Video](#wyn-video) · [WYN Vault](#wyn-vault)
- **[Jeux, apprentissage et animation](#jeux-apprentissage-et-animation)**  [Mon Premier PC](#mon-premier-pc) · [L’Atlas des lucioles](#latlas-des-lucioles) · [Rallye Panache](#rallye-panache) · [Le Gardien de l’Étoile Magique](#le-gardien-de-létoile-magique)

## IA, données et automatisation

### BI Copilot Studio

BI Copilot Studio permet à un analyste ou à un responsable métier d’interroger ses données en langage naturel. L’outil relie des fichiers CSV et Excel, BigQuery et Power BI dans un même espace. Une question sur les ventes peut ainsi donner lieu à une requête SQL ou DAX selon la source choisie.

J’ai développé l’orchestration en Python. Elle enchaîne la lecture du schéma, la génération de la requête, l’exécution via le connecteur et la restitution des résultats. L’explorateur laisse la requête consultable pour que l’analyste puisse vérifier le calcul avant l’export.

[![Explorateur SQL avec schéma des ventes et résultats pour quatre régions](galerie/captures/bi-copilot.webp)](galerie/captures/bi-copilot.webp?raw=1)

### WYN DevHub

WYN DevHub est un espace de travail local pour gérer les projets de développement utilisés avec des assistants IA. Il facilite la recherche dans les dossiers autorisés, rend les conventions de chaque projet consultables et conserve un historique des versions. L’utilisateur maîtrise les dossiers à indexer et leurs exclusions.

J’ai relié l’interface Tauri à un moteur Rust qui prépare et vérifie les changements. Avant une écriture, l’utilisateur peut relire les différences fichier par fichier et approuver la proposition. Le moteur vérifie ensuite que le fichier correspond toujours à la version examinée, ce qui évite d’appliquer un plan devenu obsolète.

[![Catalogue des conventions reconnues par les assistants de développement dans WYN DevHub](galerie/captures/devhub.webp)](galerie/captures/devhub.webp?raw=1)

### WYN App Publisher

WYN App Publisher est un logiciel de pilotage des livraisons Android. Chaque application dispose d’un parcours qui rassemble les contrôles, les décisions et les tâches à traiter. Le responsable voit ce qui bloque la prochaine étape et peut retrouver la preuve associée à un contrôle terminé.

J’ai relié le suivi des tâches à la préparation des dossiers de publication. Les informations de version, les fichiers de livraison, les textes de la fiche et ses visuels sont réunis dans le même espace. La préparation se fait en local et les actions externes sont soumises à validation.

[![Fiche d’une application fictive et parcours de publication Android dans WYN App Publisher](galerie/captures/wyn-app-publisher.webp)](galerie/captures/wyn-app-publisher.webp?raw=1)

### WYN Analytics

WYN Analytics rend les traitements de données reproductibles. Un analyste peut importer un fichier, vérifier les types et la qualité des colonnes, enchaîner des transformations, puis visualiser ou exporter le résultat. Le même projet peut être réutilisé quand un nouveau fichier arrive.

J’ai conçu un pipeline versionné comme référence commune entre l’interface React et le moteur Python. Les étapes se modifient depuis l’interface, leurs effets restent visibles et le pipeline peut générer un script Pandas. L’analyse peut ainsi être relue, rejouée ou reprise dans le code.

[![Configuration et aperçu d’un graphique de revenus par région](galerie/captures/analytics.webp)](galerie/captures/analytics.webp?raw=1)

### WYN Prospect

WYN Prospect est un CRM de prospection B2B qui centralise la recherche d’entreprises, la qualification des contacts et le suivi des campagnes. L’utilisateur vérifie la provenance des coordonnées, choisit les contacts à intégrer, puis prépare et relit les messages depuis la même interface.

J’ai conçu une interface de campagne multicanale qui associe l’e-mail et l’API officielle WhatsApp Business Platform de Meta. Le suivi distingue l’approbation du message, sa programmation et les événements de livraison renvoyés par le canal. Une équipe peut ainsi retrouver ce qui a été préparé, envoyé ou livré.

[![Vue consolidée des campagnes e-mail et WhatsApp avec leurs indicateurs de suivi](galerie/captures/prospect.webp)](galerie/captures/prospect.webp?raw=1)

## Commerce et gestion

### Parycy

[Visiter le site officiel](https://www.parycy.fr/) · [Se connecter à Parycy](https://www.parycy.fr/auth/connexion)

Parycy est une application SaaS de pilotage commercial et financier. Elle transforme les fichiers de ventes et de charges d’un commerce en tableaux de bord et rapports. Le commerçant peut comparer ses périodes, identifier ses principaux canaux de vente et examiner sa rentabilité à partir des données disponibles.

J’ai pris en charge la chaîne de l’import Excel ou CSV jusqu’à la restitution des indicateurs, avec des règles d’accès PostgreSQL par boutique. Le copilote métier s’appuie sur les indicateurs et signaux calculés pour expliquer un écart, signaler un risque ou demander une précision lorsque la question est ambiguë.

[![Page d’accueil du site officiel parycy.fr sur ordinateur](galerie/captures/parycy.webp)](galerie/captures/parycy.webp?raw=1)

[Ouvrir la capture de la page Solutions](galerie/captures/parycy-solutions.webp?raw=1) · [Consulter la page Solutions sur parycy.fr](https://www.parycy.fr/solutions)

### Veltiko Studio

[Ouvrir Veltiko Studio](https://veltiko.wyngroup.fr/)

Veltiko Studio associe une caisse web à la gestion des catalogues, des stocks et des équipes. Le personnel sélectionne ou scanne les articles depuis la caisse de son établissement. Le propriétaire gère les droits par rôle et suit les opérations de ses points de vente.

J’ai conçu la validation du ticket et la mise à jour des stocks comme une seule opération. Au bar, la sortie de stock tient compte du format vendu, par exemple une dose ou une bouteille, et des ingrédients prévus par la recette. L’application installable est disponible en français et en espagnol et synchronise les opérations en attente après une coupure. La version publique utilise des paiements simulés.

[![Caisse Veltiko Studio avec catalogue, formats de vente et détail du panier](galerie/captures/veltiko.webp)](galerie/captures/veltiko.webp?raw=1)

### CashPilot

CashPilot est un logiciel Windows de suivi des créances clients. Il centralise les factures, les règlements et les échéances pour aider une entreprise à repérer les retards, prioriser les relances et prévoir ses encaissements.

J’ai développé l’application avec Tauri, React et Rust autour d’une base SQLite chiffrée sur le poste. Après l’import, l’utilisateur peut rapprocher les règlements et les factures pour préparer une relance au bon montant, en tenant compte des règlements déjà reçus. [Voir la fiche WYN Group](https://www.wyngroup.fr/logiciels/cashpilot)

[![Tableau de bord des encaissements et des relances avec les montants floutés](galerie/captures/cashpilot.webp)](galerie/captures/cashpilot.webp?raw=1)

### RelancePro

RelancePro est un logiciel Windows de préparation des campagnes de relance. Il transforme une liste Excel ou CSV en contacts à qualifier, cas à corriger et relances prêtes à être relues. L’équipe peut traiter les doublons, les fiches incomplètes et les oppositions avant de poursuivre.

J’ai conçu le parcours autour de modèles réutilisables et d’une validation humaine avant l’envoi. La préparation fonctionne en local avec React, Tauri et SQLite. L’intégration facultative de WhatsApp Business Platform permet de relier ce travail à la messagerie professionnelle. [Voir la fiche WYN Group](https://www.wyngroup.fr/logiciels/relancepro)

[![Bibliothèque de modèles de relance avec suivi des validations](galerie/captures/relancepro.webp)](galerie/captures/relancepro.webp?raw=1)

### WYN Copilote

WYN Copilote réunit les clients, les devis, les factures, les dépenses et les règlements d’une petite entreprise. Il permet de suivre un dossier depuis la préparation du devis jusqu’au règlement de la facture et de retrouver rapidement les documents à émettre ou les paiements à vérifier.

J’ai implémenté les règles de facturation avec Laravel et Livewire. L’utilisateur contrôle les lignes et les conditions dans le brouillon. La série de numérotation est appliquée à l’émission, puis le registre conserve l’échéance et l’état d’encaissement.

[![Espace de facturation de WYN Copilote sur ordinateur](galerie/captures/copilote.webp)](galerie/captures/copilote.webp?raw=1)

### WYN Cockpit

WYN Cockpit suit le cycle d’une mission de conseil, de la qualification du prospect au pilotage de la prestation. Le consultant consigne le diagnostic et ses hypothèses, compare la situation actuelle à un scénario amélioré et reprend les calculs de retour sur investissement dans sa proposition.

J’ai modélisé ce cycle dans PostgreSQL et conçu l’interface avec Next.js et Supabase. Le tableau de bord relie les propositions, les missions et les gains estimés. Les filtres par client, période ou prestation permettent de piloter un portefeuille et de revenir aux dossiers qui composent les indicateurs.

[![Vue Pilotage de l’activité avec filtres et indicateurs commerciaux](galerie/captures/cockpit.webp)](galerie/captures/cockpit.webp?raw=1)

### CIVOREA

CIVOREA est un logiciel institutionnel de gestion des courriers et des dossiers administratifs. Le registre permet de savoir à quel service un pli a été confié, qui l’a réceptionné et quelles actions sont en attente. Le logiciel réunit également un parapheur, un agenda et des tableaux de pilotage.

J’ai conçu la reprise d’un registre existant depuis Excel ou CSV. L’utilisateur associe les colonnes, vérifie les lignes avant import et peut retrouver un pli à partir de son ancienne référence. Les droits par rôle s’appliquent à la consultation et à l’export des résultats. L’historique des remises permet de suivre le pli même après une réaffectation.

[![Registre institutionnel des courriers entrants avec des dossiers fictifs, des filtres et un accès à l’export](galerie/captures/civorea.webp)](galerie/captures/civorea.webp?raw=1)

### WYN Group

[Visiter WYN Group](https://www.wyngroup.fr/)

WYN Group présente mes prestations en data, en automatisation et en développement de logiciels. Le site oriente les commerçants et les petites entreprises vers une offre en fonction de leur besoin, comme le suivi des ventes, le traitement des retards de paiement ou la préparation des relances.

J’ai conçu le site avec Next.js et TypeScript. Les pages de Parycy, CashPilot et RelancePro suivent une structure commune qui donne rapidement accès aux usages, aux fonctions et au contact, avec des exemples propres à chaque produit.

[![Accueil du site public WYN Group](galerie/captures/wyn-group.webp)](galerie/captures/wyn-group.webp?raw=1)

## Vie quotidienne

### Quotileo

Quotileo est une application installable d’organisation personnelle et familiale. Depuis l’accueil « Mon quotidien », l’utilisateur peut organiser sa journée, préparer ses courses ou noter une dépense. Le parcours « Aidez-moi à choisir » l’oriente vers le bon outil selon ce qu’il souhaite faire ou acheter.

J’ai organisé les 14 services en trois rubriques qui couvrent la vie quotidienne, les démarches et conseils, ainsi que l’entraide et la proximité. Le catalogue et son filtre par thème restent accessibles depuis la navigation. Les fonctions personnelles, comme le budget, l’agenda et les listes de courses, s’utilisent sans compte et restent disponibles hors ligne. Les données sont enregistrées sur l’appareil, avec export et restauration de sauvegarde.

Le tableau de bord du budget rassemble désormais le solde mensuel, l’épargne et les abonnements. Les guides de démarches proposent des listes d’étapes personnalisables. L’utilisateur peut les rattacher à ses tâches ou archiver une démarche terminée pour en retrouver le récapitulatif.

[![Tableau de bord du budget Quotileo avec plafond mensuel, reste à dépenser, épargne et abonnements](galerie/captures/quotileo-budget.webp)](galerie/captures/quotileo-budget.webp?raw=1)

[Voir le catalogue des 14 services](galerie/captures/quotileo.webp?raw=1) · [Voir l’accueil Mon quotidien](galerie/captures/quotileo-accueil.webp?raw=1) · [Voir le parcours Aidez-moi à choisir](galerie/captures/quotileo-choisir.webp?raw=1)

### Toutipres

[Utiliser Toutipres](https://www.toutipres.fr/) · [Voir les outils en images](galerie/toutipres.md)

Toutipres regroupe 23 outils d’information pratique. On peut trouver un parking, repérer une station-service, vérifier un rappel de produit ou préparer une démarche depuis le même site. Les résultats s’affichent en liste, en fiche ou sur une carte selon la recherche.

J’ai conçu les recherches pour restituer la source et les limites des données. Une station reste localisable lorsque son prix est ancien, avec une indication visible. Pour un rappel de produit, la fiche explique le motif et mène à l’avis officiel.

[![Catalogue complet des 23 outils de Toutipres, avec leurs illustrations](galerie/captures/toutipres.webp)](galerie/captures/toutipres.webp?raw=1)

### Roue interactive des émotions

[Essayer la roue](https://willya336.github.io/Gestion_des_emotions/) · [Voir le code public](https://github.com/Willya336/Gestion_des_emotions)

La Roue interactive des émotions aide à identifier et à nommer un ressenti. Elle associe chaque émotion à une définition, un contexte, un exemple et des niveaux d’intensité. L’illustration reste visible pendant la lecture pour aider à rapprocher des émotions voisines.

J’ai développé une page HTML autonome qui embarque l’illustration et les contenus. Elle s’ouvre dans un navigateur et peut être utilisée hors connexion lors d’un atelier, en classe ou à la maison.

[![Roue des émotions et panneau d’explication](galerie/captures/emotions.webp)](galerie/captures/emotions.webp?raw=1)

## Documents, vidéo et outils du poste

### WYNPDF

WYNPDF est un atelier documentaire Windows pour lire, modifier et convertir des PDF. Il permet de réorganiser les pages, annoter un document, reconnaître du texte et extraire des tableaux vers Excel.

J’ai conçu en Python un parcours de conversion qui laisse l’utilisateur vérifier et corriger les cellules détectées dans une grille avant l’export. La copie de travail et son historique facilitent les reprises, tandis que les opérations de protection ou de signature génèrent un fichier distinct.

La reconnaissance de texte s’étend désormais aux manuscrits et aux photos de documents. Le traitement s’exécute localement. Un aperçu modifiable permet de relire la transcription avant de la copier ou de l’exporter.

[Voir aussi la sélection et la fusion de pages](galerie/captures/pdf-fusion.webp?raw=1)

[![Document ouvert dans WYNPDF avec le panneau des outils et les commentaires](galerie/captures/pdf.webp)](galerie/captures/pdf.webp?raw=1)

### Wyn Video

Wyn Video est un éditeur vidéo local pour Windows. Il permet d’assembler un montage multipiste, de couper les plans, de régler les transitions et de synchroniser les titres, le son et les sous-titres. Le projet conserve ces réglages pour que le montage puisse être repris avant l’export MP4.

Je développe le moteur de rendu autour des mêmes repères temporels que l’interface. Le montage, l’aperçu et l’export doivent ainsi conserver les positions des pistes, la durée des transitions et les réglages audio. Le court-métrage présenté plus bas sert de projet de montage.

[![Fenêtre de montage de Wyn Video avec un plan animé dans le moniteur et la timeline en dessous](galerie/captures/video.webp)](galerie/captures/video.webp?raw=1)

### WYN Vault

WYN Vault est un coffre chiffré hors ligne pour Windows et Android. Il classe les accès et les ressources d’un projet, centralise leurs échéances et facilite le transfert d’un inventaire entre appareils. Il s’appuie sur le format KDBX de l’écosystème KeePass.

J’ai intégré la sauvegarde et la vérification au parcours d’écriture. Sur Windows, le coffre contrôle le nouveau fichier avant de remplacer l’ancien et garde une sauvegarde chiffrée. L’import permet d’examiner les fiches avant leur ajout, tandis que les identifiants restent stables lors des mises à jour.

[![Tableau de bord Windows de WYN Vault avec les projets, ressources et échéances](galerie/captures/vault.webp)](galerie/captures/vault.webp?raw=1)

Le catalogue des ressources permet de retrouver une fiche par projet ou type d’infrastructure.

[![Liste et fiche des ressources fictives dans WYN Vault en thème clair](galerie/captures/vault-infrastructure.webp)](galerie/captures/vault-infrastructure.webp?raw=1)

## Jeux, apprentissage et animation

### Mon Premier PC

Mon Premier PC propose 31 activités pour apprendre les premiers gestes numériques sur Windows. Les trois niveaux font progresser l’enfant dans la manipulation de la souris, la perception des formes et le suivi de séquences. Les instructions parlées sont réécoutables à tout moment.

J’ai développé l’application en C# sous forme d’exécutable autonome qui embarque les voix et les illustrations. Elle fonctionne hors connexion et conserve les réglages et la progression dans le profil Windows.

[![Partie en cours avec une suite de symboles à retrouver sur les ballons](galerie/captures/premier-pc.webp)](galerie/captures/premier-pc.webp?raw=1)

### L’Atlas des lucioles

L’Atlas des lucioles est un jeu éducatif en douze étapes, conçu pour des enfants qui commencent à utiliser un ordinateur. Pour aider Milo à rallumer quatre lumières, l’enfant suit une consigne parlée, observe le geste à faire et reçoit un retour visuel avant de passer à l’étape suivante.

J’ai conçu les interactions pour accompagner l’apprentissage. Le parent peut choisir entre un déplacement en deux clics ou par glisser-déposer. Les étapes introduisent aussi des gestes simples au clavier, et le carnet permet de réécouter les mots rencontrés. L’édition portable inclut les voix françaises.

[![Milo et deux lucioles dans la forêt pendant une partie](galerie/captures/atlas.webp)](galerie/captures/atlas.webp?raw=1)

### Rallye Panache

Rallye Panache est un jeu de course Windows avec plusieurs circuits, un garage et des défis. Pendant la course, les repères visuels, les sons et la mini-carte renseignent le joueur sur sa progression et son classement.

J’ai développé en C# la boucle de jeu, la conduite, le rendu des circuits et les retours instantanés au joueur. La position sur le tracé alimente en temps réel le compteur de tours, la mini-carte et le classement à partir du même état de course.

[![Premier tour sur le circuit Quai des néons, avec vitesse, classement et mini-carte](galerie/captures/rallye.webp)](galerie/captures/rallye.webp?raw=1)

### Le Gardien de l’Étoile Magique

Le Gardien de l’Étoile Magique est un court-métrage animé en production. Le projet associe écriture, découpage et génération vidéo locale à partir d’illustrations de référence. Le scénario fixe l’action de chaque plan et le découpage organise leur succession et leur durée.

J’assemble les plans dans Wyn Video avec des pistes distinctes pour les voix, la musique, les bruitages et les sous-titres. J’ai automatisé le contrôle de la durée, de la cadence, des pistes et du décodage avant diffusion. [Voir le montage dans Wyn Video](#wyn-video)

[![Photogramme du court-métrage montrant la rencontre avec une étoile lumineuse](galerie/captures/gardien.webp)](galerie/captures/gardien.webp?raw=1)

## IA documentaire et orchestration
Pour concevoir un assistant, je pars des éléments dont il a besoin pour répondre. Une question sur un document appelle une recherche de passages. Une question sur des ventes appelle une requête sur les données. Le **RAG** (génération augmentée par la recherche) apporte le contexte documentaire. L’**orchestration** enchaîne les étapes en fonction de la question, puis rattache la réponse à sa source ou demande une précision si elle manque.

Ces choix se retrouvent dans mes projets. **BI Copilot Studio** sépare la traduction de la question, la connexion à la source, l’exécution et la lecture du résultat. **Parycy** explique les signaux déjà calculés pour une boutique. **WYN DevHub** donne à l’utilisateur la maîtrise du périmètre de lecture et des changements proposés par les assistants de développement. [BI Copilot Studio](#bi-copilot-studio) · [Parycy](#parycy) · [WYN DevHub](#wyn-devhub)

```mermaid
flowchart LR
    Q["Question métier"] --> R["Recherche dans les documents"]
    R --> S{"Source suffisante ?"}
    S -->|Oui| A["Réponse avec sa source"]
    S -->|Non| P["Demande de précision"]
```

Prenons une question que pourrait poser le lecteur de mon étude sur les radars fixes en France. **« D’où vient la commune affichée sur cette carte ? »** Voici la réponse qu’un assistant documentaire devrait pouvoir justifier avec le script d’enrichissement.

> Le fichier d'origine donne les coordonnées du radar. Pour construire la carte, j'ai associé chaque radar à la commune dont le centre est le plus proche selon le calcul du script SQL. Près d'une limite communale, ce rattachement peut différer de la commune administrative réelle.

Le lecteur peut vérifier la règle dans le script d’enrichissement géographique. La vue d’ensemble du rapport signale cette approximation dans le bloc « Qualité des données ». [Lire le script SQL](projects/Analyse_des_radars_en_France/2_sql/04_enrichissement_geographique.sql) · [Voir la vue d’ensemble](projects/Analyse_des_radars_en_France/5_images/2-Vue_d_ensemble.png)

## Quatre études de cas

Les fichiers `.pbix` se téléchargent et s’ouvrent dans Power BI Desktop. Les captures, le rapport PDF et les notebooks se consultent depuis GitHub.

### BoutiqueFR | Quelles ventes font le chiffre d'affaires ?

[Télécharger le rapport Power BI](projects/BoutiqueFR_Analytics/3_powerbi/BoutiqueFR.pbix?raw=1) · [Explorer le projet](projects/BoutiqueFR_Analytics/)

Sur une boutique fictive, j’ai commencé par contrôler en SQL les doublons, les clés orphelines et les incohérences financières. J’ai ensuite construit un modèle en étoile avec des tables de faits distinctes pour les ventes, les paiements, les expéditions et le stock. Les dimensions communes permettent de passer de la synthèse commerciale au détail des produits, des clients ou des livraisons. [Lire les requêtes de calcul des indicateurs](projects/BoutiqueFR_Analytics/2_sql/04_requetes_kpi.sql)

[![Tableau de bord Power BI de BoutiqueFR présentant la synthèse commerciale](projects/BoutiqueFR_Analytics/5_images/02-Vue_d_ensemble_commerciale.png)](projects/BoutiqueFR_Analytics/5_images/02-Vue_d_ensemble_commerciale.png)

### OpenMedic | Comment évolue la consommation d'antibiotiques en France ?

[Lire le rapport PDF](projects/openmedic/Rapport/RAPPORT_FINAL_WYN.pdf) · [Télécharger le rapport Power BI](projects/openmedic/PowerBI/Dashboard_Open_medic_WYN.pbix?raw=1) · [Ouvrir le notebook de préparation](projects/openmedic/01_exploration_nettoyage_OPEN_MEDIC_2019_2024.ipynb) · [Ouvrir le notebook de visualisation](projects/openmedic/02_visualisation.ipynb)

J’ai préparé six années de données de l’Assurance Maladie avec Python et Pandas. Le notebook documente le filtrage des antibiotiques, le traitement des valeurs manquantes et la construction du fichier d’analyse. Les visualisations permettent de comparer la trajectoire de chaque classe entre 2019 et 2024 et de repérer les années qui demandent un examen plus détaillé. [Explorer le projet](projects/openmedic/)

[![Vue globale du rapport OpenMedic sur les antibiotiques en France](projects/openmedic/Images/Vision_globale.png)](projects/openmedic/Images/Vision_globale.png)

### Centre d'appels | Quand le service atteint-il ses objectifs ?

[Télécharger le rapport Power BI](projects/Call_Center_Performance_Analysis/Dashboard_Call_Center_Performance_Analysis_WYN.pbix?raw=1) · [Explorer le projet](projects/Call_Center_Performance_Analysis/)

Pour un directeur régional, j’ai conçu un rapport Power BI qui relie l’activité du service, les revenus et la performance des équipes. Après la préparation dans Power Query, le modèle relationnel et les mesures DAX permettent d’examiner ensemble le volume traité et le temps d’attente. Le lecteur part de la synthèse et peut isoler un site, un manager ou un type d’appel pour approfondir l’écart.

[![Vue globale du service client dans le rapport Power BI](projects/Call_Center_Performance_Analysis/Images/Vision_globale_du_service_client.png)](projects/Call_Center_Performance_Analysis/Images/Vision_globale_du_service_client.png)

### Radars fixes | Quels territoires sont les plus équipés ?

[Télécharger le rapport Power BI](projects/Analyse_des_radars_en_France/3_powerbi/dashboard_radars.pbix?raw=1) · [Explorer le projet](projects/Analyse_des_radars_en_France/)

J’ai enrichi les coordonnées des radars en SQL pour permettre une comparaison par territoire. La jointure répète la population du département sur chaque ligne de radar. J’ai donc écrit une mesure DAX qui compte cette population une seule fois par département avant de calculer le ratio. La vue d’ensemble rassemble la carte, les indicateurs clés, la répartition des radars et les limites des données.

[![Vue d’ensemble des radars fixes en France avec les indicateurs, la carte et les répartitions](projects/Analyse_des_radars_en_France/5_images/2-Vue_d_ensemble.png)](projects/Analyse_des_radars_en_France/5_images/2-Vue_d_ensemble.png)

**Accès par outil** · [SQL](sql/) · [Python](python/) · [Power BI](powerbi/)

## Travaillons ensemble

Vous recrutez sur un poste à la croisée de l'IA et de la data, ou vous portez un projet d'assistant documentaire ou de pilotage métier ? Dites-moi ce que votre équipe cherche à comprendre, quelles données elle utilise et ce qu'elle voudrait pouvoir décider.

[Me contacter sur LinkedIn](https://www.linkedin.com/in/wilfriedya) · [Me contacter via WYN Group](https://www.wyngroup.fr/contact) · [Découvrir WYN Group](https://www.wyngroup.fr/)
