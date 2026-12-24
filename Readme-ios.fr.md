<p align="center">
<img src="logo/app_name.png"/>
</p>

## Sommaire

1. [Introduction](#introduction)
2. [Résumé des fonctionnalités](#résumé-des-fonctionnalités)
3. [Cartes](#cartes)
   * [Téléchargement d'une carte](#téléchargement-dune-carte)
   * [Import d'une archive](#import-dune-archive)
4. [Fonctionnalités](#fonctionnalités)
   * [Mesurer une distance](#mesurer-une-distance)
   * [Afficher la vitesse](#afficher-la-vitesse)
   * [Ajouter un marqueur](#ajout-de-marqueurs)
   * [Ajouter un repère](#ajout-de-points-de-repère)
   * [Verrouiller la vue sur la position courante](#verrouiller-la-vue-sur-la-position-courante)
   * [Visualiser un enregistrement en temps réel](#visualiser-un-enregistrement-en-temps-réel)
   * [Importer une trace GPX](#import-dun-fichier-gpx)
   * [S'enregistrer au format GPX](#enregistrement-gpx)
   * [Suivre une trace](#suivre-une-trace)
5. [Paramètres](#paramètres)
   * [Démarrer sur la dernière carte](#démarrer-sur-la-dernière-carte)
   * [Mode de rotation](#mode-de-rotation)
6. [Sauvegardez vos cartes](#sauvegardez-vos-cartes)
7. [Cartes IGN](doc/ign_layers.fr.md)
8. [Contact](#contact)


## Introduction

TrekMe est une application pour iPhone et iPad permettant de se localiser sur une carte topographique,
sans nécessiter de connexion internet (sauf chez soi au moment de créer la carte). Il est possible de
télécharger des cartes IGN (France, Belgique et Espagne), USGS, Swiss Topo, Ordnance Survey et
OpenStreetMap.
 
L'accent a été mis sur la faible consommation des ressources, pour *maximiser l'autonomie* lors d'une 
randonnée. L'application est aussi très fluide de manière générale.

L'application est organisée en quatre onglets, en bas de l'écran : Cartes (vos cartes), Traces,
Paramètres et Premium. Une carte s'ouvre en plein écran, par-dessus les onglets : pour revenir là où
vous l'avez ouverte, utilisez le bouton de fermeture en haut à gauche de la carte.

La première fois que TrekMe a besoin de votre position, iOS vous demande l'autorisation d'y accéder.
Choisissez "Autoriser lorsque l'app est active" : cela suffit pour toutes les fonctionnalités, y
compris l'[enregistrement GPX](#enregistrement-gpx) et le [suivi de trace](#suivre-une-trace) lorsque
l'écran est verrouillé. Si vous avez refusé, vous pouvez changer d'avis à tout moment dans l'app
Réglages : ouvrez les réglages de TrekMe, puis "Position". Laissez aussi "Position exacte" activée :
sans elle, votre position n'est qu'approximative.

## Résumé des fonctionnalités

* Création de cartes depuis l'application :
    - IGN France (requiert TrekMe Pro)
    - Swiss Topo
    - USA : USGS
    - IGN Espagne
    - IGN Belgique
    - Royaume-Uni : Ordnance Survey
    - OpenStreetMap
* Marqueurs (possibilité d'ajout de commentaire et de photos)
* GPX : import de trace et enregistrement
* Indicateur d'orientation
* Indicateur de vitesse
* Indicateur de distance à vol d'oiseau
* Verrouiller la vue à la position courante


Certaines fonctionnalités requièrent un abonnement premium, disponible depuis l'onglet Premium :

* Créez autant de dossiers que vous voulez pour organiser vos parcours
* Pas de limite de taille de carte
* Ajoutez des balises pour alerter à l'approche de lieux précis sur la carte
* … et plus

## Cartes

### Téléchargement d'une carte

Une carte est téléchargée depuis une source de cartes (un fournisseur). L'app Plans est un exemple
de source très connu, mais ses cartes ne sont pas idéales pour la randonnée.

Les cartes IGN sont parfaites pour cela. Elles couvrent la France entière ainsi que les DOM-TOM 
(Guadeloupe, Martinique, Réunion, Tahiti, etc.). Pour les États-Unis, il y a l'USGS.
Il est important de noter que tous les pays n'ont pas un service national équivalent de l'IGN. 
Pour le reste, les cartes OpenStreetMap ont une couverture mondiale ; et la version OpenStreetMap HD 
offre un bien meilleur niveau de qualité.

Certains fournisseurs de carte nécessitent un abonnement, pour l'instant seulement l'IGN (TrekMe Pro)
et OpenStreetMap HD (TrekMe Plus ou Pro). Pour les autres, le téléchargement est gratuit en deçà d'un
certain seuil.

Dans l'onglet Cartes, utilisez le bouton "+" en haut à droite de la liste des cartes. La création de
carte s'ouvre en plein écran : pour la quitter, utilisez le bouton de fermeture en haut à gauche.

La carte s'ouvre sur la dernière zone affichée (lors de la première utilisation, elle se centre sur
votre position). Vous pouvez changer le fond de carte à l'aide du bouton en haut à droite :

<p align="center">
<img src="doc/images/ios/map-creation-fr.jpg" width="300">
</p>

La plupart des fournisseurs de cartes n'ont qu'une couverture partielle du globe. À l'exception
d'OpenStreetMap, qui couvre le monde entier, l'USGS par exemple ne couvre que les États-Unis, l'IGN
Espagne que l'Espagne, etc.

Vous pouvez alors zoomer et vous déplacer sur la zone qui vous intéresse.

Si zoomer manuellement sur la zone qui vous intéresse n'est pas la méthode la plus facile, il
existe trois autres possibilités :

- Centrer sur votre position avec le bouton position en haut de l'écran.
- Rechercher un lieu particulier avec le bouton recherche. 
- Importer une trace GPX. Pour cela, dépliez le menu en haut à droite (les trois petits points), puis
sélectionnez "Importer un fichier GPX". La trace sera aussi ajoutée à la carte une fois téléchargée.
Pour l'IGN, c'est aussi depuis ce menu qu'on peut [superposer des couches](doc/ign_layers.fr.md).

Quand vous avez trouvé la bonne zone, ajustez si besoin la position des deux ronds bleus qui
définissent la zone à télécharger. Puis appuyez sur "Valider" en bas de l'écran. Un menu s'affiche
alors avant de valider le téléchargement :

<p align="center">
<img src="doc/images/ios/map-configuration-fr.jpg" width="300">
</p>

Les fournisseurs de carte proposent différents niveaux de zoom, allant de 1 (niveau globe) à 18 
(carte très détaillée).
Dans la plupart des cas, vous ne voulez pas des niveaux 1 à 10, et le niveau 17 est rarement
nécessaire. 
Il est conseillé de conserver les réglages par défaut, en particulier pour le niveau minimum,
sauf si vous savez ce que vous faites. 

La quantité d'images qui seront téléchargées dépend directement de la taille de la zone et du
choix des niveaux de zoom min et max. Plus le niveau de zoom min est petit et plus le niveau max est
grand, plus la quantité à télécharger est importante. Le plus simple est donc d'ajuster la zone à 
télécharger.
Ceci est indiqué par l'estimation de la taille de la carte en Mo.
Il est important de noter que télécharger plusieurs centaines de Mo peut prendre des heures... Il est
 donc fortement recommandé de ne sélectionner que la zone dont vous avez besoin.

Quand tout est ok, utilisez le bouton "Télécharger". Le téléchargement démarre, et vous pouvez suivre
sa progression en haut de la liste des cartes, où un bouton permet aussi de l'annuler.

Contrairement à un enregistrement GPX, le téléchargement ne se poursuit pas en arrière-plan : gardez
TrekMe ouvert, écran allumé, jusqu'à la fin. Si vous passez à une autre app ou si l'écran se verrouille,
le téléchargement s'interrompt peu après et la carte reste incomplète (voir
[Reprendre un téléchargement interrompu](#reprendre-un-téléchargement-interrompu)).

Quand le téléchargement est terminé, un message vous en informe et une nouvelle carte est disponible
dans la liste des cartes.
Vous pouvez la personnaliser en lui associant une image de présentation, qui apparaîtra dans la liste
des cartes. Pour ce faire, faites un appui long sur la carte dans la liste des cartes, puis choisissez
"Changer l'image" dans le menu qui apparaît.

#### Reprendre un téléchargement interrompu

Lorsqu'un téléchargement de carte est interrompu (manuellement, ou parce que vous avez quitté TrekMe
pendant le téléchargement par exemple), la carte est incomplète. Ceci est indiqué dans la liste des
cartes :

<p align="center">
<img src="doc/images/ios/download-aborted-fr.jpg" width="150">
</p>

Dans les 24 heures qui suivent le début du téléchargement, TrekMe vous propose de le reprendre depuis
la liste des cartes. Par ailleurs, lorsque vous ouvrez une carte incomplète, TrekMe vous propose de la
réparer (c'est aussi possible depuis les réglages de la carte, avec "Analyser & réparer") : seules les
parties manquantes de la carte sont alors téléchargées.
La réparation est gratuite pendant les 30 jours qui suivent le téléchargement de la carte. Au-delà, elle
nécessite TrekMe Plus ou Pro.


### Import d'une archive

Une archive est un fichier zip créé avec la fonction de [sauvegarde](#sauvegardez-vos-cartes), par vous ou
par quelqu'un d'autre. Pour l'importer, allez dans l'onglet Cartes, puis dans le menu en
haut à droite de la liste des cartes > "Importer une archive de carte".
Appuyez alors sur le bouton "Sélection du dossier d'archives", au milieu de l'écran. Naviguez vers le
dossier qui contient la ou les archives et sélectionnez-le. TrekMe liste alors les archives reconnues,
que vous pouvez importer individuellement.
L'archive doit se trouver dans un dossier accessible depuis l'app Fichiers : si quelqu'un vous l'a
envoyée (par e-mail par exemple), enregistrez-la d'abord dans Fichiers.

   
## Fonctionnalités

### Mesurer une distance

Il y a deux manières de mesurer une distance dans TrekMe :

*Distance à vol d'oiseau*

C'est une option en haut à droite alors qu'une carte est affichée : "Mesurer une distance".
Ajustez la mesure en déplaçant les deux ronds bleus.

<p align="center">
<img src="doc/images/ios/distance-fr.jpg" width="300">
</p>

*Distance le long d'une trace*

Quand on fait une randonnée en suivant une trace, il est parfois utile de connaître la distance entre
deux points le long de la trace. Cela permet par exemple de connaître la distance restante avec un 
point particulier, et évaluer si on a assez de temps pour faire l'aller-retour.

Il s'agit d'un mode à activer/désactiver dans les options d'une trace : appuyez sur la trace, puis
dans le menu (les trois petits points) du panneau qui s'affiche, cochez "Distance sur trace".
Deux ronds bleus apparaissent alors sur la trace. La portion de la trace entre les deux ronds est en
rouge et sa longueur est indiquée :

<p align="center">
<img src="doc/images/ios/dist-on-track-fr.jpg" width="300">
</p>

La distance affichée tient compte du dénivelé *si* la trace contient l'information d'altitude pour
chacun des points.

### Afficher la vitesse

C'est une option du menu en haut à droite alors qu'une carte est affichée : "Afficher vitesse".
La vitesse s'affiche au bout de quelques secondes.

<p align="center">
<img src="doc/images/ios/speed-fr.jpg" width="300">
</p>

### Ajout de marqueurs

Utilisez le bouton "+" en haut à droite, puis choisissez "Marqueur".
Un nouveau marqueur s'affiche au centre de l'écran, comme celui-ci :

<p align="center">
<img src="doc/images/ios/new-marker-fr.jpg" width="300">
</p>

La présence du rond bleu indique que le marqueur peut être déplacé. Pour cela, appuyez 
avec un doigt dans la zone bleue et déplacez le marqueur à l'endroit désiré.
Quand vous êtes satisfait de sa position, appuyez une fois sur le rond bleu. Le marqueur est 
désormais fixé à son emplacement.

Si on appuie sur le marqueur, une bulle comme celle-ci s'affiche :

<p align="center">
<img src="doc/images/ios/marker-popup-fr.jpg" width="300">
</p>

On peut alors :

* Afficher l'itinéraire vers le marqueur dans Plans (icône en haut à droite)
* Modifier le marqueur (changer son nom, ajouter un commentaire, une photo)
* Déplacer le marqueur (il reprend sa forme avec le rond bleu, indiquant qu'il peut être déplacé)
* Supprimer le marqueur


### Ajout de points de repère

Un point de repère est un marqueur spécial. Une ligne de couleur violette se dessine entre votre 
position actuelle et le repère, avec la distance qui vous en sépare. De cette manière, vous pouvez
vous fixer un objectif éloigné et toujours voir à l'écran la direction du repère.
Pour ajouter un repère, utilisez le même bouton que pour les marqueurs, puis choisissez "Repère".

<p align="center">
<img src="doc/images/ios/landmark-1-fr.jpg" width="300">
</p>

En général, on affiche en même temps l'orientation. On peut aussi en ajouter plusieurs :

<p align="center">
<img src="doc/images/ios/landmark-2-fr.jpg" width="300">
</p>

### Verrouiller la vue sur la position courante

Parfois, on veut que la vue reste centrée sur notre position (on ne veut pas que le point bleu sorte 
de l'écran). Pour cela, il faut activer le verrouillage sur la position. Depuis le menu en haut à
droite, cochez "Verrouiller la position". Dans ce mode, à chaque fois que l'application reçoit
votre position (par défaut, tous les 5 m parcourus), la vue se déplace et le point bleu reste au
centre.

### Visualiser un enregistrement en temps réel

Par défaut, lorsque vous lancez un [enregistrement GPX](#enregistrement-gpx),
l'enregistrement en cours s'affiche sur votre carte, sous forme de trace orange.
Cela ne fonctionne que pour les cartes qui couvrent la zone dans laquelle vous êtes au moment de 
l'enregistrement.

Même si vous passez à une autre app ou verrouillez l'écran, vous retrouverez la trace en temps réel sur
votre carte, tant que l'enregistrement est en cours.

<p align="center">
<img src="doc/images/ios/live-route-fr.jpg" width="300">
</p>

### Import d'un fichier GPX

Il existe deux manières d'importer un fichier GPX : soit on importe la trace dans une carte (méthode 1),
soit on importe dans toutes les cartes qui peuvent contenir la trace (méthode 2).

#### Méthode 1 : import gpx dans une carte

Alors que vous visionnez une carte, utilisez le menu en haut à droite, puis sélectionnez 
"Gérer les traces". Vous arrivez sur l'écran de gestion des traces. Utilisez le bouton
"Importer un fichier GPX" en bas à droite.

#### Méthode 2 : import gpx dans toutes les cartes

Dans l'onglet Traces, utilisez le bouton "+" en haut à droite de l'écran, puis
"Importer des fichiers GPX".

Sélectionnez alors le ou les fichiers gpx à importer. La trace sera alors importée dans toutes les
cartes qui peuvent l'afficher.

### Enregistrement GPX

Il est possible d'enregistrer votre parcours au format GPX. Une fois l'enregistrement arrêté, la trace
apparaît dans l'onglet Traces et est automatiquement ajoutée aux cartes qui la couvrent.

Un enregistrement GPX peut être lancé depuis n'importe quelle carte, à l'aide du bouton en bas à gauche :

<p align="center">
<img src="doc/images/ios/recording-button-fr.jpg" width="300">
</p>

Appuyez une fois sur le bouton pour démarrer un enregistrement, et une nouvelle fois pour l'arrêter.
Pendant l'enregistrement, un bouton de pause apparaît en dessous, et la distance, les dénivelés positif
et négatif et la durée s'affichent en bas de l'écran.
L'enregistrement continue même si vous passez à une autre app ou verrouillez l'écran : iOS l'indique
par un indicateur bleu en haut de l'écran. L'autorisation de localisation "Lorsque l'app est active"
suffit pour cela, car un enregistrement en cours compte comme une utilisation de l'app.

En revanche, ne forcez pas la fermeture de TrekMe pendant un enregistrement (en balayant l'app vers le
haut dans le sélecteur d'apps) : cela interrompt l'enregistrement.

### Suivre une trace

Parfois, on souhaite utiliser le moins possible le téléphone. Mais on prend le risque de se tromper 
de chemin et de s'en apercevoir assez tard, ce qui peut significativement prolonger la randonnée.

Pour éviter ce problème, le suivi de trace permet d'être alerté quand on s'écarte de plus de 50 m (par défaut)
d'une trace. Cette fonctionnalité n'est disponible qu'avec les offres premium.
Le suivi de trace se lance depuis une carte, dans le menu en haut à droite :

<p align="center">
<img src="doc/images/ios/track-follow-fr.jpg" width="300">
</p>

Puis, sélectionnez la trace à suivre en appuyant dessus sur la carte. La trace sélectionnée prend 
alors un léger contour noir.

<p align="center">
<img src="doc/images/ios/track-follow-selected-fr.jpg" width="300">
</p>

Le suivi de trace continue même si vous passez à une autre app ou verrouillez l'écran, à condition que :
- TrekMe soit autorisé à accéder à votre position ("Lorsque l'app est active" suffit)
- Le Service de localisation soit activé sur l'appareil (Réglages > Confidentialité et sécurité >
  Service de localisation)
- Vous ne forciez pas la fermeture de TrekMe

Lorsque vous vous écartez de la trace, TrekMe émet un son, fait vibrer l'appareil et affiche une
notification. Le son est joué même en mode silencieux, au volume des médias (musique, vidéos) : veillez
à ce qu'il ne soit pas à zéro. Si TrekMe n'est pas autorisé à envoyer des notifications, vous entendrez
l'alerte, mais l'appareil ne vibrera pas et l'alerte n'apparaîtra pas sur l'écran verrouillé. Vous
pouvez les autoriser dans l'app Réglages : ouvrez les réglages de TrekMe, puis "Notifications".


## Paramètres

Les paramètres de TrekMe se trouvent dans l'onglet Paramètres.

### Démarrer sur la dernière carte

Par défaut, TrekMe démarre sur la liste des cartes. Mais vous pouvez aussi démarrer sur la dernière 
carte visitée : réglez-le dans la section "Général" > "Lancer TrekMe sur".


### Mode de rotation

Vous pouvez sélectionner parmi trois modes de rotation :

* Aucune rotation (mode par défaut)
* Tourner la carte selon l'orientation
* Rotation libre

*Tourner la carte selon l'orientation*

Dans ce mode, la carte s'oriente en fonction de l'orientation de votre appareil *si* vous activez l'affichage de
l'orientation (lors du visionnage d'une carte, menu en haut à droite > Afficher l'orientation).
Lorsque l'orientation est activée, apparaît également en bas à droite une petite boussole, dont
l'aiguille rouge indique le Nord. Vous pouvez à tout moment choisir de désactiver temporairement la 
rotation de la carte en désactivant l'affichage de l'orientation. Dans ce cas, la carte s'aligne sur
le Nord et la boussole disparaît. À noter que dans ce mode, appuyer sur la boussole n'a aucun effet.
Par exemple :

<p align="center">
<img src="doc/images/ios/rotation-oriented-fr.jpg" width="300">
</p>

*Rotation libre*

Dans ce mode, vous pouvez tourner la carte à volonté. La boussole s'affiche toujours, et appuyer dessus
aligne la carte sur le Nord. Vous pouvez aussi afficher ou masquer l'orientation, sans conséquence sur
l'alignement de la carte.

## Sauvegardez vos cartes

Toutes les cartes sont supprimées si TrekMe est supprimé de votre appareil. Elles ne font pas non plus
partie des sauvegardes de l'appareil (iCloud ou ordinateur), car elles sont volumineuses : si vous
restaurez votre appareil ou en configurez un nouveau à partir d'une sauvegarde, vous ne les
retrouverez pas. Il vous est donc fortement conseillé d'utiliser la fonctionnalité de sauvegarde
intégrée à TrekMe. Cela vous permettra de restaurer vos cartes si vous changez de téléphone par exemple.

Pour créer une archive, depuis la liste des cartes, faites un appui long sur la carte (ou utilisez le
menu en haut à droite > "Afficher les options des cartes", puis les trois petits points de la carte),
puis choisissez "Modifier".

Dans les réglages de la carte, section "Carte", utilisez le bouton "Sauvegarder".
Un message vous explique alors que vous devez choisir le dossier dans lequel l'archive sera créée. Vous
pouvez choisir le dossier que vous voulez, ou créer un nouveau dossier et le nommer (par exemple)
"TrekMe_sauvegardes".
Si vous continuez la procédure, l'archive est créée et vous pouvez suivre la progression dans les
réglages de la carte. Restez dans TrekMe pendant la sauvegarde : si vous quittez l'application,
elle peut être suspendue jusqu'à votre retour.

Une archive contient tout ce qui est relatif à la carte (calibration, marqueurs, repères, etc.), à
l'exception des traces. Les traces, elles, font partie des sauvegardes de l'appareil. Vous pouvez
aussi les partager au format GPX depuis l'onglet Traces.

Une fois archivée, une carte peut être restaurée avec la fonctionnalité d'[import d'archive](#import-dune-archive).

## Contact

Pour toute question, problème ou suggestion, écrivez à [plr.devs@gmail.com](mailto:plr.devs@gmail.com).
