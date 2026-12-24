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
   * [Dossier de téléchargement](#dossier-de-téléchargement)
   * [Mode de rotation](#mode-de-rotation)
6. [Sauvegardez vos cartes](#sauvegardez-vos-cartes)
7. [Partage de carte](#partage-de-carte)
8. [Cartes IGN](doc/ign_layers.fr.md)
9. [Que faire si...](doc/troubleshoot/troubleshoot.fr.md)


## Introduction

TrekMe est une application Android permettant de se localiser sur une carte topographique, sans 
nécessiter de connexion internet (sauf chez soi au moment de créer la carte). Il est possible de
télécharger des cartes IGN (France, Belgique et Espagne), USGS, Swiss Topo, Ordnance Survey et
OpenStreetMap.
 
L'accent a été mis sur la faible consommation des ressources, pour *maximiser l'autonomie* lors d'une 
randonnée. L'application est aussi très fluide de manière générale.

L'application est organisée en quatre onglets, en bas de l'écran : Cartes (vos cartes), Traces,
Paramètres et Premium. Une carte s'ouvre en plein écran, par-dessus les onglets : pour revenir là où
vous l'avez ouverte, utilisez le bouton de fermeture en haut à gauche de la carte (ou le geste
retour).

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

Une carte est téléchargée depuis une source de cartes (un fournisseur). Google Maps est un exemple de
source très connu, mais ses cartes ne sont pas idéales pour la randonnée.

Les cartes IGN sont parfaites pour cela. Elles couvrent la France entière ainsi que les DOM-TOM 
(Guadeloupe, Martinique, Réunion, Tahiti, etc.). Pour les États-Unis, il y a l'USGS.
Il est important de noter que tous les pays n'ont pas un service national équivalent de l'IGN. 
Pour le reste, les cartes OpenStreetMap ont une couverture mondiale ; et la version OpenStreetMap HD 
offre un bien meilleur niveau de qualité.

Certains fournisseurs de carte nécessitent un abonnement, pour l'instant seulement l'IGN (TrekMe Pro)
et OpenStreetMap HD (TrekMe Plus ou Pro). Pour les autres, le téléchargement est gratuit en deçà d'un
certain seuil.

Dans l'onglet Cartes, utilisez le bouton "+" en bas à droite de la liste des cartes. La création de
carte s'ouvre en plein écran : pour la quitter, utilisez le bouton de fermeture en haut à gauche.

La carte s'ouvre sur la dernière zone affichée (lors de la première utilisation, elle se centre sur
votre position). Vous pouvez changer le fond de carte à l'aide du bouton en haut à droite :

<p align="center">
<img src="doc/images/android/map-creation-fr.jpg" width="300">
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
<img src="doc/images/android/map-configuration-fr.jpg" width="300">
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

Quand tout est ok, utilisez le bouton "Télécharger". Un service est alors lancé, et une notification 
vous en informe. Depuis le gestionnaire de notifications de votre téléphone, vous pouvez :

* Voir la progression du téléchargement
* Annuler le téléchargement

Quand le service a fini le téléchargement, vous recevez une notification et une nouvelle carte est 
disponible dans la liste des cartes.
Vous pouvez la personnaliser en lui associant une image de présentation, qui apparaîtra dans la liste
des cartes. Pour ce faire, faites un appui long sur la carte dans la liste des cartes, puis choisissez
"Changer l'image" dans le menu qui apparaît.

#### Reprendre un téléchargement interrompu

Lorsqu'un téléchargement de carte est interrompu (manuellement, ou par extinction de l'appareil par
exemple), la carte est incomplète. Ceci est indiqué dans la liste des cartes :

<p align="center">
<img src="doc/images/android/download-aborted-fr.jpg" width="150">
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

   
## Fonctionnalités

### Mesurer une distance

Il y a deux manières de mesurer une distance dans TrekMe :

*Distance à vol d'oiseau*

C'est une option en haut à droite alors qu'une carte est affichée : "Mesurer une distance".
Ajustez la mesure en déplaçant les deux ronds bleus.

<p align="center">
<img src="doc/images/android/distance-fr.jpg" width="300">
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
<img src="doc/images/android/dist-on-track-fr.jpg" width="300">
</p>

La distance affichée tient compte du dénivelé *si* la trace contient l'information d'altitude pour
chacun des points.

### Afficher la vitesse

C'est une option du menu en haut à droite alors qu'une carte est affichée : "Afficher vitesse".
La vitesse s'affiche au bout de quelques secondes.

<p align="center">
<img src="doc/images/android/speed-fr.jpg" width="300">
</p>

### Ajout de marqueurs

Utilisez le bouton d'ajout en haut à droite (le marqueur avec un "+"), puis choisissez "Marqueur".
Un nouveau marqueur s'affiche au centre de l'écran, comme celui-ci :

<p align="center">
<img src="doc/images/android/new-marker-fr.jpg" width="300">
</p>

La présence du rond bleu indique que le marqueur peut être déplacé. Pour cela, appuyez 
avec un doigt dans la zone bleue et déplacez le marqueur à l'endroit désiré.
Quand vous êtes satisfait de sa position, appuyez une fois sur le rond bleu. Le marqueur est 
désormais fixé à son emplacement.

Si on appuie sur le marqueur, une bulle comme celle-ci s'affiche :

<p align="center">
<img src="doc/images/android/marker-popup-fr.jpg" width="300">
</p>

On peut alors :

* Lancer Google Maps pour naviguer vers le marqueur (icône en haut à droite)
* Modifier le marqueur (changer son nom, ajouter un commentaire, une photo)
* Déplacer le marqueur (il reprend sa forme avec le rond bleu, indiquant qu'il peut être déplacé)
* Supprimer le marqueur


### Ajout de points de repère

Un point de repère est un marqueur spécial. Une ligne de couleur violette se dessine entre votre 
position actuelle et le repère, avec la distance qui vous en sépare. De cette manière, vous pouvez
vous fixer un objectif éloigné et toujours voir à l'écran la direction du repère.
Pour ajouter un repère, utilisez le même bouton que pour les marqueurs, puis choisissez "Repère".

<p align="center">
<img src="doc/images/android/landmark-1-fr.jpg" width="300">
</p>

En général, on affiche en même temps l'orientation. On peut aussi en ajouter plusieurs :

<p align="center">
<img src="doc/images/android/landmark-2-fr.jpg" width="300">
</p>

### Verrouiller la vue sur la position courante

Parfois, on veut que la vue reste centrée sur notre position (on ne veut pas que le point bleu sorte 
de l'écran). Pour cela, il faut activer le verrouillage sur la position. Depuis le menu en haut à
droite, cochez "Verrouiller la position". Dans ce mode, à chaque fois que l'application reçoit
votre position (toutes les 4 secondes par défaut), la vue se déplace et le point bleu reste au centre.

### Visualiser un enregistrement en temps réel

Par défaut, lorsque vous lancez un [enregistrement GPX](#enregistrement-gpx),
l'enregistrement en cours s'affiche sur votre carte, sous forme de trace orange.
Cela ne fonctionne que pour les cartes qui couvrent la zone dans laquelle vous êtes au moment de 
l'enregistrement.

Même si vous quittez TrekMe, vous retrouverez la trace en temps réel sur votre carte, tant que 
l'enregistrement est en cours.

<p align="center">
<img src="doc/images/android/live-route-fr.jpg" width="300">
</p>

### Import d'un fichier GPX

Il existe deux manières d'importer un fichier GPX : soit on importe la trace dans une carte (méthode 1),
soit on importe dans toutes les cartes qui peuvent contenir la trace (méthode 2).

#### Méthode 1 : import gpx dans une carte

Alors que vous visionnez une carte, utilisez le menu en haut à droite, puis sélectionnez 
"Gérer les traces". Vous arrivez sur l'écran de gestion des traces. Utilisez le bouton
"Importer un fichier GPX" en bas à droite.

#### Méthode 2 : import gpx dans toutes les cartes

Dans l'onglet Traces, utilisez le bouton "+" en bas à droite de l'écran, puis
"Importer des fichiers GPX".

Sélectionnez alors le ou les fichiers gpx à importer. La trace sera alors importée dans toutes les
cartes qui peuvent l'afficher.

### Enregistrement GPX

Il est possible d'enregistrer votre parcours au format GPX. Une fois l'enregistrement arrêté, la trace
apparaît dans l'onglet Traces et est automatiquement ajoutée aux cartes qui la couvrent.

Un enregistrement GPX peut être lancé depuis n'importe quelle carte, à l'aide du bouton en bas à gauche :

<p align="center">
<img src="doc/images/android/recording-button-fr.jpg" width="300">
</p>

Appuyez une fois sur le bouton pour démarrer un enregistrement, et une nouvelle fois pour l'arrêter.
Pendant l'enregistrement, un bouton de pause apparaît en dessous, et la distance, les dénivelés positif
et négatif et la durée s'affichent en bas de l'écran.
Quand un enregistrement est en cours, un service spécifique est lancé et fonctionne même si vous
quittez TrekMe.
Si vous avez Android 10 ou plus, vous devez vous assurer que :

- TrekMe a l'autorisation de localisation en mode "Toujours autoriser", et pas seulement si l'application est en cours d'utilisation. 
- l'optimisation de la batterie est désactivée pour TrekMe.

Sinon, des points risquent de ne pas être enregistrés, et des lignes droites apparaîtront sur la trace.

### Suivre une trace

Parfois, on souhaite utiliser le moins possible le téléphone. Mais on prend le risque de se tromper 
de chemin et de s'en apercevoir assez tard, ce qui peut significativement prolonger la randonnée.

Pour éviter ce problème, le suivi de trace permet d'être alerté quand on s'écarte de plus de 50 m (par défaut)
d'une trace. Cette fonctionnalité n'est disponible qu'avec les offres premium.
Le suivi de trace se lance depuis une carte, dans le menu en haut à droite :

<p align="center">
<img src="doc/images/android/track-follow-fr.jpg" width="300">
</p>

Puis, sélectionnez la trace à suivre en appuyant dessus sur la carte. La trace sélectionnée prend 
alors un léger contour noir.

<p align="center">
<img src="doc/images/android/track-follow-selected-fr.jpg" width="300">
</p>

Le suivi de trace fonctionne grâce à un service en tâche de fond. Ce service ne peut fonctionner que 
si toutes les conditions suivantes sont remplies :
- L'optimisation de la batterie est désactivée pour TrekMe
- L'autorisation de localisation est réglée sur "toujours autoriser"
- La localisation est activée sur l'appareil


## Paramètres

Les paramètres de TrekMe se trouvent dans l'onglet Paramètres.

### Démarrer sur la dernière carte

Par défaut, TrekMe démarre sur la liste des cartes. Mais vous pouvez aussi démarrer sur la dernière 
carte visitée : réglez-le dans la section "Général" > "Lancer TrekMe sur".


### Dossier de téléchargement

Par défaut, TrekMe enregistre tout sur la mémoire interne. Mais si vous avez une carte SD, **et** que
 celle-ci est montée en tant que **stockage amovible**, alors vous pouvez l'utiliser pour stocker 
 certaines de vos cartes.

**Attention**

Quelle que soit la version d'Android, toutes les cartes stockées sur carte SD seront supprimées si TrekMe est 
désinstallé (c'est une contrainte du système Android). 
Reportez-vous à la section [Sauvegardez vos cartes](#sauvegardez-vos-cartes) pour voir comment contourner cette
contrainte.

Dans la section "Dossier racine" > "Répertoire sélectionné", vous avez le choix entre "Mémoire interne"
et "Carte SD" si vous avez une carte SD. Sinon, vous n'avez d'autre choix que d'utiliser la mémoire
interne.

<p align="center">
<img src="doc/images/android/download-dir-fr.jpg" width="300">
</p>

Sur la carte SD, les cartes sont enregistrées dans le dossier
`Android/data/com.peterlaurence.trekme/files/maps`.

Une fois le répertoire modifié, votre prochain téléchargement de carte utilisera ce dossier. Mais 
les cartes existantes ne sont pas déplacées.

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
<img src="doc/images/android/rotation-oriented-fr.jpg" width="300">
</p>

*Rotation libre*

Dans ce mode, vous pouvez tourner la carte à volonté. La boussole s'affiche toujours, et appuyer dessus
aligne la carte sur le Nord. Vous pouvez aussi afficher ou masquer l'orientation, sans conséquence sur
l'alignement de la carte.

## Sauvegardez vos cartes

À partir d'Android 10, toutes les cartes (qu'elles soient sur mémoire interne ou carte SD) sont supprimées
si TrekMe est désinstallé. Il vous est donc fortement conseillé d'utiliser la fonctionnalité de sauvegarde
intégrée à TrekMe. Cela vous permettra de restaurer vos cartes si vous changez de téléphone par exemple.

Pour créer une archive, depuis la liste des cartes, faites un appui long sur la carte (ou utilisez le
menu en haut à droite > "Afficher les options des cartes", puis les trois petits points de la carte),
puis choisissez "Modifier".

Dans les réglages de la carte, section "Carte", utilisez le bouton "Sauvegarder".
Un message vous explique alors que vous devez choisir le dossier dans votre téléphone dans lequel
l'archive sera créée. Vous pouvez choisir le dossier que vous voulez, ou créer un nouveau dossier et le
nommer (par exemple) "TrekMe_sauvegardes".
Si vous continuez la procédure, l'archive est créée et vous pouvez suivre la progression dans la zone
de notification du téléphone. Restez dans TrekMe pendant la sauvegarde : si vous quittez l'application,
elle peut être suspendue jusqu'à votre retour.

Une archive contient tout ce qui est relatif à la carte (calibration, marqueurs, repères, etc.), à
l'exception des traces. Pour conserver vos traces, partagez-les au format GPX depuis l'onglet
Traces.

Une fois archivée, une carte peut être restaurée avec la fonctionnalité d'[import d'archive](#import-dune-archive).

## Partage de carte

Une carte est parfois volumineuse et longue à télécharger. Quand un(e) ami(e) a aussi TrekMe, vous
pouvez lui envoyer directement une de vos cartes. Cela fonctionne avec la Wifi, sans nécessité d'être
à proximité d'une box ou un hotspot : la communication se fait directement avec l'autre appareil (qui
lui aussi doit activer sa Wifi). Veillez donc bien à activer la Wifi pour la suite, et faites en sorte 
que les deux appareils soient relativement proches (même si des transferts ont réussi avec plusieurs
mètres de distance, l'expérience montre que plus ils sont proches, moins il y a de risque d'erreur).
Point important : la localisation doit être active sur les deux appareils pendant la procédure.

Dans l'onglet Cartes, ouvrez le menu en haut à droite de la liste des cartes, puis
"Recevoir et envoyer". L'interface propose un bouton pour
recevoir une carte, et un autre pour envoyer. Lorsque vous choisissez de recevoir, l'interface indique
qu'elle est en attente de réception. Les deux appareils cherchent à établir un canal de communication.
Cette phase peut durer plusieurs minutes ; il faut être patient(e).
Pendant ce temps, votre ami(e) utilise le bouton d'envoi, et choisit alors la carte à envoyer.

Quand la connexion est établie, le transfert commence et vous pouvez voir la progression en temps réel.
Si tout se passe bien, le transfert va jusqu'au bout et une magnifique émoticône vous l'indique. Dans
le cas contraire, et en particulier si le transfert s'est interrompu en cours de chargement, une nouvelle
tentative peut réussir (ce sont les aléas de la Wifi).

Si les deux appareils mettent vraiment trop de temps à se connecter et à débuter le transfert (plus
de 5 min), essayez d'arrêter et relancer respectivement la réception et l'envoi. En dernier recours,
redémarrez les deux appareils puis retentez la procédure.
