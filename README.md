# Wilfried YA | IA appliquée, logiciels métier et analyse de données

Je conçois et développe des **assistants IA, des chaînes de traitement de données et des logiciels métier**. Je prends en charge le parcours complet, de la modélisation des données et des règles métier à l’interface. Une équipe peut ainsi interroger ses données, vérifier l’origine d’une réponse et retrouver le calcul qui a produit un indicateur.

- **IA appliquée et orchestration.** Je conçois des assistants RAG qui s’appuient sur les documents sources. Dans BI Copilot Studio, j’orchestre le passage d’une question métier à une requête SQL ou DAX, son exécution via le connecteur adapté et la lecture du résultat. [Voir BI Copilot Studio](#bi-copilot-studio)
- **Data engineering et BI.** Dans WYN Analytics, j’ai conçu des pipelines de transformation versionnés qui génèrent du code Python Pandas et peuvent être rejoués sur de nouveaux fichiers. Mes études Power BI montrent également mon travail sur la qualité des données, la modélisation SQL et les mesures DAX. [Voir WYN Analytics](#wyn-analytics) · [Voir mes études BI](#quatre-études-de-cas)
- **Logiciels métier.** Avec Parycy, j’ai construit un SaaS qui relie le contrôle des imports Excel et CSV au suivi du chiffre d’affaires et de la rentabilité par boutique. Le commerçant peut partir de ses fichiers de ventes, comparer ses canaux et retrouver les résultats dans ses rapports. [Voir Parycy](#parycy)

[Sites en ligne](#sites-et-applications-en-ligne) · [Mes projets](#mes-projets) · [IA documentaire et orchestration](#ia-documentaire-et-orchestration) · [Études de cas BI](#quatre-études-de-cas) · [Contact](#travaillons-ensemble)

## Sites et applications en ligne

- **Parycy** - Analyse des ventes et de la rentabilité pour les commerces. [Visiter le site officiel](https://www.parycy.fr/)
- **Veltiko Studio** - Caisse de démonstration pour boutique et bar. [Ouvrir l’application](https://veltiko.wyngroup.fr/)
- **Toutipres** - Outils de recherche locale et services du quotidien. [Utiliser Toutipres](https://www.toutipres.fr/)
- **Roue interactive des émotions** - Explorer les émotions dans le navigateur. [Essayer la roue](https://willya336.github.io/Gestion_des_emotions/)
- **WYN Group** - Présentation de mes prestations et logiciels, dont CashPilot et RelancePro. [Visiter WYN Group](https://www.wyngroup.fr/) · [Fiche CashPilot](https://www.wyngroup.fr/logiciels/cashpilot) · [Fiche RelancePro](https://www.wyngroup.fr/logiciels/relancepro)

## Mes projets

Les 22 logiciels et créations sont présentés ci-dessous, avec leur fiche et leurs captures. Les [quatre études de cas BI](#quatre-études-de-cas) donnent aussi accès aux rapports et au code public.

- **[IA, données et automatisation](#ia-données-et-automatisation)**  [BI Copilot Studio](#bi-copilot-studio) · [WYN DevHub](#wyn-devhub) · [WYN Analytics](#wyn-analytics) · [WYN Prospect](#wyn-prospect)
- **[Commerce et gestion](#commerce-et-gestion)**  [Parycy](#parycy) · [Veltiko Studio](#veltiko-studio) · [CashPilot](#cashpilot) · [RelancePro](#relancepro) · [WYN Copilote](#wyn-copilote) · [WYN Cockpit](#wyn-cockpit) · [CIVOREA](#civorea) · [WYN Group](#wyn-group)
- **[Vie quotidienne](#vie-quotidienne)**  [Quotileo](#quotileo) · [Toutipres](#toutipres) · [Roue interactive des émotions](#roue-interactive-des-émotions)
- **[Documents, vidéo et outils du poste](#documents-vidéo-et-outils-du-poste)**  [WYNPDF](#wynpdf) · [Wyn Video](#wyn-video) · [WYN Vault](#wyn-vault)
- **[Jeux, apprentissage et animation](#jeux-apprentissage-et-animation)**  [Mon Premier PC](#mon-premier-pc) · [L’Atlas des lucioles](#latlas-des-lucioles) · [Rallye Panache](#rallye-panache) · [Le Gardien de l’Étoile Magique](#le-gardien-de-létoile-magique)

## IA, données et automatisation

### BI Copilot Studio

Un responsable commercial veut comparer les ventes par région sans apprendre le langage de chaque outil BI. J’ai conçu une application Python qui fait passer la question métier d’un modèle de langage à un connecteur capable d’interroger la source. Un fichier CSV ou Excel, BigQuery et Power BI ont des schémas et des langages différents. La couche de connecteurs prend en charge ces différences et ramène un résultat exploitable dans une interface commune.

L’explorateur permet de voir le schéma, de relire la requête exécutée et de contrôler le tableau avant de l’exporter. La capture montre cette étape de vérification sur un jeu de ventes de démonstration. C’est la partie que je veux rendre visible dans un copilote BI : le chemin qui mène de la question au chiffre.

[![Explorateur SQL avec schéma des ventes et résultats pour quatre régions](galerie/captures/bi-copilot.webp)](galerie/captures/bi-copilot.webp?raw=1)

### WYN DevHub

Lorsqu’une équipe utilise plusieurs assistants de développement, chacun doit retrouver les bonnes conventions et intervenir dans un périmètre défini. J’ai conçu DevHub comme un catalogue local Windows. L’utilisateur choisit les dossiers accessibles, examine les exclusions, puis autorise l’indexation. La recherche et l’historique des versions permettent ensuite de retrouver une consigne ou de comprendre pourquoi un fichier a évolué.

Les écritures suivent un parcours distinct. Le plan indique le fichier concerné, la version attendue et les différences proposées. Il est examiné avant application, et le service Rust vérifie que la version correspond encore au plan. La vue « Assistants et conventions » montre comment les règles d’un projet sont reconnues par les différents outils. L’application assemble une interface Tauri et un moteur local Rust.

[![Catalogue des conventions reconnues par les assistants de développement dans WYN DevHub](galerie/captures/devhub.webp)](galerie/captures/devhub.webp?raw=1)

### WYN Analytics

Un nettoyage réalisé une fois dans un tableur devient difficile à reproduire quand le fichier suivant arrive. J’ai construit WYN Analytics autour d’un pipeline versionné. L’analyste importe ses données, contrôle les types et la qualité des colonnes, puis enregistre ses transformations dans un projet. Il peut revenir sur une étape, reprendre l’analyse et exporter le résultat avec le code Python Pandas généré à partir du pipeline.

Le moteur Python gère les données et le projet, tandis que l’interface React permet de régler les opérations et d’en visualiser les effets. Le graphique de chiffre d’affaires par région illustre la dernière étape de ce travail. Il reste rattaché à un projet dont les réglages et transformations peuvent être retrouvés.

[![Configuration et aperçu d’un graphique de revenus par région](galerie/captures/analytics.webp)](galerie/captures/analytics.webp?raw=1)

### WYN Prospect

WYN Prospect suit le travail qui commence quand on identifie une entreprise et se poursuit après la première prise de contact. L’utilisateur organise ses recherches, examine les sources des coordonnées, sélectionne les contacts à ajouter et prépare ses campagnes. J’ai conçu le parcours pour que la provenance d’une information et l’état du contact restent consultables pendant la qualification et la relecture.

Le suivi tient compte du canal. Une acceptation par le serveur de messagerie et une livraison confirmée sur WhatsApp correspondent à des événements différents. Les campagnes, les messages à revoir et les envois programmés ont donc leurs propres états. La démonstration montre la vue consolidée avec des campagnes fictives et des envois simulés.

[![Quatre campagnes fictives avec suivi des envois et des réponses par e-mail ou WhatsApp](galerie/captures/prospect.webp)](galerie/captures/prospect.webp?raw=1)

## Commerce et gestion

### Parycy

[Visiter le site officiel](https://www.parycy.fr/) · [Se connecter à Parycy](https://www.parycy.fr/auth/connexion)

Un commerçant peut disposer de plusieurs exports de ventes et avoir du mal à comparer ses périodes ou à expliquer une baisse de chiffre d’affaires. Avec Parycy, j’ai relié l’import CSV ou Excel, la préparation des données, les indicateurs SQL et leur restitution dans les écrans de pilotage et les rapports. Les règles d’accès dans PostgreSQL isolent les données de chaque boutique.

Le copilote métier s’appuie sur les signaux déjà calculés pour la boutique et la période choisies. Il peut expliquer un indicateur, faire ressortir un risque ou demander une précision si la question est ambiguë.

[![Page d’accueil du site officiel parycy.fr sur ordinateur](galerie/captures/parycy.webp)](galerie/captures/parycy.webp?raw=1)

[Ouvrir la capture de la page Solutions](galerie/captures/parycy-solutions.webp?raw=1) · [Consulter la page Solutions sur parycy.fr](https://www.parycy.fr/solutions)

### Veltiko Studio

[Ouvrir Veltiko Studio](https://veltiko.wyngroup.fr/)

Dans une boutique ou un bar, l’encaissement doit rester rapide alors que le propriétaire doit pouvoir suivre les stocks, les taxes et les droits des salariés. J’ai conçu Veltiko Studio avec deux interfaces pour ces usages. Le salarié accède à la caisse de son établissement et sélectionne, saisit ou scanne les articles. Sur la partie gestion, le propriétaire choisit les accès par rôle et par établissement.

Un ticket validé retire les ingrédients des lots de stock selon la recette du produit. Le catalogue et les ventes en attente disposent d’un mécanisme de synchronisation visible dans la caisse. La démonstration PWA, en français et en espagnol, permet de suivre le parcours avec des établissements, des articles et des paiements fictifs.

[![Sélection des produits et panier en caisse](galerie/captures/veltiko.webp)](galerie/captures/veltiko.webp?raw=1)

### CashPilot

CashPilot aide une petite entreprise à passer d’un tableau de factures à une liste d’encaissements à suivre. L’utilisateur importe ses données, rapproche les factures et les paiements, puis examine le reste à encaisser, les retards et les échéances. Ces informations alimentent les prévisions et permettent de préparer les relances à partir de la situation de chaque client.

J’ai développé ce poste de travail avec Tauri, React et Rust, autour d’une base SQLite chiffrée sur l’ordinateur. Ce choix permet de consulter son suivi sans service distant. Les échanges externes, comme l’envoi par messagerie, interviennent quand l’utilisateur utilise cette intégration. [Voir la fiche WYN Group](https://www.wyngroup.fr/logiciels/cashpilot)

[![Tableau de bord des encaissements et des relances avec les montants floutés](galerie/captures/cashpilot.webp)](galerie/captures/cashpilot.webp?raw=1)

### RelancePro

RelancePro part d’un fichier de prospects et aboutit à une liste de relances que l’équipe peut vérifier. À l’import CSV ou Excel, l’application aide à repérer les doublons, les fiches incomplètes et les oppositions. Ces cas restent visibles dans les files de travail afin qu’un responsable puisse les traiter avant de décider de poursuivre une campagne.

Le parcours associe le nettoyage des contacts, les modèles de message et leur validation. L’application Windows fonctionne en local avec React, Tauri et SQLite. Les intégrations de messagerie sont facultatives. La capture montre l’étape de préparation des modèles dans la démonstration, avec le statut des textes et les contacts concernés. [Voir la fiche WYN Group](https://www.wyngroup.fr/logiciels/relancepro)

[![Bibliothèque de modèles de relance dans la session de démonstration de RelancePro](galerie/captures/relancepro.webp)](galerie/captures/relancepro.webp?raw=1)

### WYN Copilote

WYN Copilote est mon application de gestion quotidienne pour une petite entreprise. Elle relie les fiches clients, les devis, la facturation, les dépenses et le suivi des règlements. J’ai construit le parcours de facturation autour d’états explicites. Le brouillon permet de vérifier les lignes et les conditions, puis l’émission applique la série de numérotation prévue. La facture peut ensuite être retrouvée avec son échéance et son état d’encaissement.

Laravel et Livewire portent les écrans et la logique métier. Les migrations, les tests de facturation et les procédures de sauvegarde font partie de la livraison. La capture montre un brouillon fictif dans le registre de facturation.

[![Espace de facturation de WYN Copilote sur ordinateur](galerie/captures/copilote.webp)](galerie/captures/copilote.webp?raw=1)

### WYN Cockpit

WYN Cockpit suit une mission de conseil de la première discussion au pilotage. Après avoir qualifié le prospect, je peux consigner le diagnostic et ses hypothèses, comparer la situation actuelle à un scénario amélioré, puis préparer une proposition avec les éléments déjà renseignés. Le calcul du retour sur investissement sert à étayer la discussion sur la mission.

J’ai modélisé ces étapes dans PostgreSQL et construit l’interface avec Next.js et Supabase. Le tableau de pilotage rapproche les propositions, les missions et les gains estimés. Les filtres par client, période ou prestation permettent de passer d’une vue d’ensemble à un portefeuille précis.

[![Vue Pilotage de l’activité avec filtres et indicateurs commerciaux](galerie/captures/cockpit.webp)](galerie/captures/cockpit.webp?raw=1)

### CIVOREA

Un courrier physique continue de circuler après son enregistrement. Pour que chaque service sache s’il doit remettre, réceptionner ou traiter le pli, j’ai modélisé les passages entre l’accueil, le cabinet et les services destinataires. Le registre conserve la référence, l’affectation et les confirmations de réception. CIVOREA étend ce suivi au parapheur, à l’agenda et à la médiation.

La difficulté est de rendre la circulation lisible tout en respectant les périmètres d’accès de chaque rôle. La recette couvre par exemple le passage d’un pli fictif de l’accueil à la direction avec une remise intermédiaire. L’intranet Python dispose d’une configuration SQLite pour la recette et d’un mode PostgreSQL pour un serveur central. La capture montre le registre de démonstration.

[![Registre des courriers entrants dans CIVOREA avec dossiers fictifs et filtres](galerie/captures/civorea.webp)](galerie/captures/civorea.webp?raw=1)

### WYN Group

[Visiter WYN Group](https://www.wyngroup.fr/)

Le site WYN Group permet à un commerçant ou à une petite entreprise de partir d’un problème concret, comme le suivi des ventes ou les factures en retard, puis de trouver le logiciel ou la prestation qui lui correspond. J’ai organisé les pages de Parycy, CashPilot et RelancePro autour de l’usage, des fonctionnalités et de la prise de contact.

Le socle Next.js et TypeScript réutilise la même structure de navigation et de présentation pour les offres. Chaque produit conserve sa page et ses exemples. Ce travail montre comment je rends un logiciel métier compréhensible pour des personnes qui le découvrent en ligne.

[![Accueil du site public WYN Group](galerie/captures/wyn-group.webp)](galerie/captures/wyn-group.webp?raw=1)

## Vie quotidienne

### Quotileo

J’ai conçu Quotileo comme une application installable pour retrouver des tâches personnelles sur ordinateur ou téléphone : budget, agenda, courses, repas et démarches. La recherche et les favoris aident à accéder aux outils récurrents. Les saisies personnelles sont conservées dans le navigateur, et le service worker prépare l’utilisation hors ligne après une première ouverture.

Dans le comparateur de courses, deux emballages de tailles différentes deviennent comparables par conversion du prix à la même unité. L’écran de démonstration montre les deux prix au kilo et leur écart. Le calcul répond ainsi à une décision concrète qu’on peut prendre devant un rayon.

[![Comparaison de deux prix au kilo et résultat Produit B moins cher](galerie/captures/quotileo.webp)](galerie/captures/quotileo.webp?raw=1)

### Toutipres

[Utiliser Toutipres](https://www.toutipres.fr/) · [Voir les outils en images](galerie/toutipres.md)

Toutipres regroupe des recherches locales et des informations pratiques comme les parkings, les prix du carburant et les rappels de produits. J’ai conçu des formulaires qui reprennent les critères utiles à chaque recherche et présentent le résultat sous forme de fiche, de liste ou de carte selon le besoin. Les liens vers les sources permettent de vérifier un résultat ou de poursuivre une démarche.

La qualité des informations fait partie du produit. Une station peut rester utile sur une carte même si son prix est ancien ou si le carburant est en rupture. Ces états apparaissent dans le résultat. Le catalogue présente les 23 outils avec leurs illustrations. La galerie dédiée permet d’ouvrir les écrans sur ordinateur, dont une recherche RappelConso avec ses résultats.

[![Catalogue complet des 23 outils de Toutipres, avec leurs illustrations](galerie/captures/toutipres.webp)](galerie/captures/toutipres.webp?raw=1)

### Roue interactive des émotions

[Essayer la roue](https://willya336.github.io/Gestion_des_emotions/) · [Voir le code public](https://github.com/Willya336/Gestion_des_emotions)

Parler de ce que l’on ressent commence parfois par trouver le bon mot. J’ai transformé la roue des émotions en une page interactive. La sélection sur l’illustration affiche une définition, un contexte d’utilisation, un exemple et l’intensité du ressenti. L’illustration reste visible pendant la lecture pour permettre de comparer plusieurs émotions.

La page tient dans un fichier HTML autonome qui intègre son illustration. Elle peut être ouverte en classe ou à la maison sans installation et reste utilisable hors connexion.

[![Roue des émotions et panneau d’explication](galerie/captures/emotions.webp)](galerie/captures/emotions.webp?raw=1)

## Documents, vidéo et outils du poste

### WYNPDF

Un tableau reçu en PDF doit parfois être repris dans Excel pour être filtré ou rapproché d’autres données. J’ai conçu WYNPDF pour garder une étape de contrôle entre la détection et l’export. La grille permet d’examiner et de corriger les cellules avant de générer le fichier.

L’atelier Windows, développé en Python, réunit aussi le réagencement des pages, les annotations et la reconnaissance de texte. Les modifications courantes passent par une copie de travail et son historique. L’utilisateur peut reprendre une opération sur le document, et les fonctions de protection ou de signature produisent un fichier distinct.

La capture de la documentation montre le PDF ouvert en thème clair, avec le catalogue des outils à gauche et le fil de commentaires à droite. [Voir aussi la sélection et la fusion de pages](galerie/captures/pdf-fusion.webp?raw=1)

[![Document de démonstration ouvert dans WYNPDF avec le panneau des outils et les commentaires](galerie/captures/pdf.webp)](galerie/captures/pdf.webp?raw=1)

### Wyn Video

Je développe Wyn Video pour monter des séquences localement sur Windows. Le projet enregistre les médias, les coupes, les réglages et les pistes d’image, de son et de sous-titres. On peut déplacer le curseur, ajuster un raccord, modifier un titre ou extraire une piste audio, puis contrôler le résultat dans l’aperçu avant un export MP4.

Le sujet technique qui m’intéresse ici est la cohérence entre ce que l’on règle sur la timeline et ce que le moteur rend. La position des sous-titres, la durée d’une transition et les niveaux du son doivent rester cohérents à la lecture comme à l’export. Le projet est en développement. La capture montre un montage pilote de court-métrage.

[![Fenêtre de montage de Wyn Video avec un plan animé dans le moniteur et la timeline en dessous](galerie/captures/video.webp)](galerie/captures/video.webp?raw=1)

### WYN Vault

WYN Vault est un coffre hors ligne pour Windows et Android. Je l’ai conçu pour organiser les accès et les ressources d’un projet, retrouver leurs échéances et déplacer un inventaire d’un appareil à l’autre. Le format chiffré KDBX s’appuie sur l’écosystème KeePass. Les fiches conservent leurs identifiants lors des mises à jour.

La sauvegarde fait partie du parcours de modification. Sur Windows, le coffre rouvre le nouveau fichier pour le vérifier avant de remplacer l’ancien et conserve une sauvegarde chiffrée. L’import permet de vérifier le lot avant écriture. Le tableau de bord présenté ici utilise un coffre fictif.

[![Tableau de bord Windows du coffre de démonstration WYN Vault](galerie/captures/vault.webp)](galerie/captures/vault.webp?raw=1)

**Infrastructure.** Le catalogue permet de retrouver une ressource par projet et par type, puis d’ouvrir sa fiche. Les exemples ci-dessous appartiennent au coffre de recette.

[![Liste et fiche des ressources fictives dans WYN Vault en thème clair](galerie/captures/vault-infrastructure.webp)](galerie/captures/vault-infrastructure.webp?raw=1)

## Jeux, apprentissage et animation

### Mon Premier PC

Mon Premier PC est une application éducative Windows en français qui propose 31 activités sur trois niveaux. J’ai associé des gestes informatiques à des consignes parlées que l’enfant peut réécouter. Dans « Attrape les ballons », il repère une suite de symboles et clique sur les ballons dans le bon ordre. Le jeu exerce à la fois l’attention et la précision à la souris.

L’application C# embarque les voix et les illustrations dans un exécutable autonome. Une famille peut la copier sur un ordinateur et lancer une activité hors connexion. Les réglages et la progression sont conservés dans le profil Windows.

[![Partie en cours avec une suite de symboles à retrouver sur les ballons](galerie/captures/premier-pc.webp)](galerie/captures/premier-pc.webp?raw=1)

### L’Atlas des lucioles

Dans L’Atlas des lucioles, l’enfant accompagne Milo pour rallumer quatre lumières au cours de douze étapes. J’ai conçu les consignes pour qu’il puisse avancer sans savoir lire. Une voix annonce la tâche, une main montre le geste, et un signe visuel indique quand passer à la suite. Le carnet permet de réécouter les mots rencontrés.

Le choix des interactions sert l’apprentissage. Un déplacement peut se faire en deux clics ou par glisser-déposer selon le réglage choisi par le parent. Les étapes introduisent aussi des gestes simples au clavier. L’édition Windows portable embarque le jeu et les voix françaises.

[![Milo et deux lucioles dans la forêt pendant une partie](galerie/captures/atlas.webp)](galerie/captures/atlas.webp?raw=1)

### Rallye Panache

Rallye Panache est un jeu de course Windows. J’y ai construit le rendu du circuit, la conduite, le classement en course et le retour sonore dans une même application C#. La position sur le tracé détermine en permanence ce qu’affichent la mini-carte, le compteur de tours et le classement.

Le jeu propose un garage, des défis et plusieurs circuits. Sur « Quai des néons », les virages, les rivaux et les repères visuels donnent au joueur les informations dont il a besoin pour adapter sa trajectoire. Cette réalisation montre mon travail sur l’interaction en temps réel, du calcul de l’état du jeu à ce que le joueur voit et entend.

[![Premier tour sur le circuit Quai des néons, avec vitesse, classement et mini-carte](galerie/captures/rallye.webp)](galerie/captures/rallye.webp?raw=1)

### Le Gardien de l’Étoile Magique

Le Gardien de l’Étoile Magique est un court-métrage en production. J’utilise ce projet pour travailler le passage d’une illustration à un plan animé, puis son intégration à une séquence. La génération vidéo s’exécute localement à partir d’illustrations de référence. Le scénario et le découpage donnent à chaque plan une action et une durée prévues.

Le pilote est assemblé dans Wyn Video avec des pistes distinctes pour les voix, la musique, les bruitages et les sous-titres. Des scripts vérifient la cadence, la durée, la présence des pistes et le décodage. Le photogramme ci-dessous correspond à la rencontre, que l’on retrouve également dans le montage. [Voir la fenêtre de Wyn Video](#wyn-video)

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
