<p align="center">
<img src="logo/app_name.png"/>
</p>

## Summary

1. [Overview](#overview)
2. [Features summary](#features-summary)
3. [Maps](#maps)
   * [Download a map](#download-a-map)
   * [Import an archive](#import-an-archive)
4. [Features](#features)
   * [Measure a distance](#measure-a-distance)
   * [Show the speed](#show-the-speed)
   * [Add a marker](#add-markers)
   * [Add a landmark](#add-landmarks)
   * [Lock the view on current position](#lock-the-view-on-current-position)
   * [Visualize a recording in real time](#visualize-a-recording-in-real-time)
   * [Import a GPX track](#import-a-gpx-track)
   * [GPX recording](#gpx-recording)
   * [Follow a track](#follow-a-track)
5. [Settings](#settings)
   * [Start on the last map](#start-on-the-last-map)
   * [Download folder](#download-folder)
   * [Rotation mode](#rotation-mode)
6. [Save your maps](#save-your-maps)
7. [Map sharing](#map-sharing)
8. [What should I do when...](doc/troubleshoot/troubleshoot.md)


## Overview

TrekMe is an Android app to see your position on a topographic map, without needing an internet
connection (except at home, when creating the map). You can download maps from IGN (France, Belgium
and Spain), USGS, Swiss Topo, Ordnance Survey and OpenStreetMap.

TrekMe is designed to use few resources, to *maximize battery life* during a hike. The app is also
very smooth overall.

The app is organized in four tabs, at the bottom of the screen: Maps (your maps), Tracks, Settings
and Premium. A map opens full screen, over the tabs: to return to where you opened it from, use the
close button at the top left of the map (or the back gesture).

## Features summary

* In-app map creation:
    - IGN France (requires TrekMe Pro)
    - Swiss Topo
    - USA: USGS
    - IGN Spain
    - IGN Belgium
    - United Kingdom: Ordnance Survey
    - OpenStreetMap
* Markers (with optional comments and photos)
* GPX: track import and recording
* Orientation indicator
* Speed indicator
* Distance indicator (as the crow flies)
* Lock the view on the current position


Some features require a premium subscription, available from the Premium tab:

* Create as many folders as you want to organize your tracks
* No map size limit
* Add beacons to be alerted when approaching specific places on the map
* … and more

## Maps

### Download a map

A map is downloaded from a map source (a provider). Google Maps is a well-known example, but its maps
aren't ideal for hiking.

National mapping agencies provide much better maps for that. For example, USGS covers the USA, and
IGN covers the whole of France, including its overseas territories (Guadeloupe, Martinique, Réunion,
Tahiti, etc.). Note that not every country has such a service. Elsewhere, OpenStreetMap has worldwide
coverage, and OpenStreetMap HD offers much better quality.

Some providers require a subscription: for now, only IGN France (TrekMe Pro) and OpenStreetMap HD
(TrekMe Plus or Pro). With the other providers, downloads are free up to a certain map size.

In the Maps tab, use the "+" button at the bottom right of the map list. Map creation opens full
screen: to leave it, use the close button at the top left.

The map opens on the last area you viewed (the first time, it centers on your position). You can
switch to another layer with the button at the top right:

<p align="center">
<img src="doc/images/android/map-creation-en.jpg" width="300">
</p>

Most providers only cover part of the world. Except for OpenStreetMap, which covers the entire world,
USGS for example only covers the USA, IGN Spain only covers Spain, etc.

You can then zoom and pan to the area you're interested in.

If zooming in manually isn't the easiest way to find your area, there are three other options:

- Center on your position, with the location button at the top of the screen.
- Search for a particular place, with the search button.
- Import a GPX track. To do so, open the menu at the top right (the three dots), then select
"Import GPX file". The track will also be added to the map once it's downloaded.
For IGN France, this menu is also where you can add overlay layers ("Overlay layers").

Once you've found the right area, adjust the position of the two blue circles if needed: they define
the area to download. Then press "Validate" at the bottom of the screen. A menu then appears, from
which you start the download:

<p align="center">
<img src="doc/images/android/map-configuration-en.jpg" width="300">
</p>

Map providers offer different zoom levels, from 1 (the whole globe) to 18 (a very detailed map).
In most cases, you don't want levels 1 to 10, and level 17 is rarely needed.
Unless you know what you're doing, it's advised to keep the default settings, especially for the
minimum level.

The number of tiles to download directly depends on the size of the area and on the minimum and
maximum zoom levels. The lower the minimum level and the higher the maximum level, the more there is
to download. So the simplest thing to do is to adjust the area to download.
The estimated map size, in MB, reflects this.
Note that downloading hundreds of MB can take hours, so it's highly recommended to only select the
area you need.

When everything is ok, press the "Download" button. A download service starts, and a notification
tells you so. From your phone's notification area, you can:

* See the download progress
* Cancel the download

When the service has finished downloading, you get a notification and a new map is available in the
map list.
You can give it a thumbnail image, which appears in the map list. To do so, long press the map in the
map list, then choose "Change thumbnail image" in the menu that appears.

#### Resume an interrupted download

When a map download is interrupted (manually, or when the device shuts down for example), the map is
incomplete. The map list shows it:

<p align="center">
<img src="doc/images/android/download-aborted-en.jpg" width="150">
</p>

Within 24 hours after the download started, TrekMe offers to resume it from the map list. Also, when
you open an incomplete map, TrekMe offers to repair it (you can also do it from the map settings, with
"Analyze & repair"): only the missing parts of the map are then downloaded.
Repairing is free for 30 days after the map was downloaded. After that, it requires TrekMe Plus or
Pro.


### Import an archive

An archive is a zip file created with the [backup](#save-your-maps) feature, by you or by someone
else. To import it, go to the Maps tab, then the top-right menu of the map list >
"Import map archive".
Then press the "Select archives folder" button in the middle of the screen. Navigate to the folder
that contains the archive(s) and select it. TrekMe then lists the recognized archives, which you can
import individually.


## Features

### Measure a distance

There are two ways to measure a distance in TrekMe:

*As the crow flies*

While viewing a map, it's an option of the top-right menu: "Measure distance".
Adjust the measurement by dragging the two blue circles.

<p align="center">
<img src="doc/images/android/distance-en.jpg" width="300">
</p>

*Along a track*

When hiking along a track, it's sometimes handy to know the distance between two points of the track.
For example, you can find out the remaining distance to a particular point, and evaluate whether you
have enough time to get there and back.

This mode is enabled or disabled from the track's options: tap the track, then in the menu (the three
dots) of the panel that appears, check "Distance on track".
Two blue circles then appear on the track. The portion of the track between the two circles is
highlighted in red, and its length is shown:

<p align="center">
<img src="doc/images/android/dist-on-track-en.jpg" width="300">
</p>

The distance accounts for elevation *only if* the track contains elevation data for each point.

### Show the speed

While viewing a map, it's an option of the top-right menu: "Show speed".
The speed appears after a few seconds.

<p align="center">
<img src="doc/images/android/speed-en.jpg" width="300">
</p>

### Add markers

Use the add button at the top right (the marker with a "+"), then choose "Marker".
A new marker appears at the center of the screen, like this one:

<p align="center">
<img src="doc/images/android/new-marker-en.jpg" width="300">
</p>

The blue circle means that the marker can be moved. To move it, press inside the blue area and drag
the marker where you want it.
When you're satisfied with its position, tap the blue circle once. The marker is now fixed in place.

Tapping the marker shows a popup like this one:

<p align="center">
<img src="doc/images/android/marker-popup-en.jpg" width="300">
</p>

From there, you can:

* Navigate to the marker with Google Maps (top-right icon)
* Edit the marker (change its name, add a comment or a photo)
* Move the marker (the blue circle shows again, meaning it can be moved)
* Delete the marker


### Add landmarks

A landmark is a special marker. A purple line is drawn between your current position and the
landmark, along with the distance between them. This way, you can set yourself a distant goal and
always see its direction on the screen.
To add a landmark, use the same button as for markers, then choose "Landmark".

<p align="center">
<img src="doc/images/android/landmark-1-en.jpg" width="300">
</p>

Usually, you also show your orientation at the same time. You can also add several landmarks:

<p align="center">
<img src="doc/images/android/landmark-2-en.jpg" width="300">
</p>

### Lock the view on current position

Sometimes, you want the view to stay centered on your position (so that the blue dot never leaves the
screen). To do that, lock the view on your position: from the top-right menu, check
"Lock on position". In this mode, every time the app receives your position (every 4 seconds by
default), the view moves and the blue dot stays at the center.

### Visualize a recording in real time

By default, when you start a [GPX recording](#gpx-recording), the ongoing recording is shown on your
map as an orange track.
This only works for maps that cover the area you're in while recording.

Even if you leave TrekMe, you'll find the live track on your map when you come back, as long as the
recording is running.

<p align="center">
<img src="doc/images/android/live-route-en.jpg" width="300">
</p>

### Import a GPX track

There are two ways to import a GPX file: either you import the track into one map (method 1), or into
all the maps that can display the track (method 2).

#### Method 1: import into one map

While viewing a map, use the top-right menu, then select "Manage tracks". You land on the track
management screen. Use the "Import GPX file" button at the bottom right.

#### Method 2: import into all maps

In the Tracks tab, use the "+" button at the bottom right of the screen, then "Import GPX files".

Then select the GPX file(s) to import. The tracks are imported into all the maps that can display
them.

### GPX recording

You can record your route in GPX format. Once the recording is stopped, the track appears in the
Tracks tab and is automatically added to the maps that cover it.

A GPX recording can be started from any map, with the button at the bottom left:

<p align="center">
<img src="doc/images/android/recording-button-en.jpg" width="300">
</p>

Tap the button once to start a recording, and once more to stop it. While recording, a pause button
appears below it, and the distance, elevation gain and loss, and duration are shown at the bottom of
the screen.
While recording, a dedicated service runs, even if you leave TrekMe.
If you have Android 10 or above, make sure that:

- the location permission for TrekMe is set to "Allow all the time", and not just while using the app.
- battery optimization is disabled for TrekMe.

Otherwise, some points may not be recorded, and straight lines will appear on the track.

### Follow a track

Sometimes, you want to use your phone as little as possible. But then you risk taking the wrong path
and noticing it quite late, which can significantly lengthen the hike.

To avoid this, track following alerts you when you move more than 50 m away from a track (this
threshold can be changed in the settings). This feature is only available with the premium offers.
Track following is started from a map, in the top-right menu > "Follow a track":

<p align="center">
<img src="doc/images/android/track-follow-en.jpg" width="300">
</p>

Then, select the track to follow by tapping it on the map. The selected track then gets a thin black
outline.

<p align="center">
<img src="doc/images/android/track-follow-selected-en.jpg" width="300">
</p>

Track following runs as a background service. This service only works if all the following
conditions are met:
- Battery optimization is disabled for TrekMe
- The location permission is set to "Allow all the time"
- Location is enabled on the device


## Settings

TrekMe's settings are in the Settings tab.

### Start on the last map

By default, TrekMe starts on the map list. But you can also start on the last viewed map: set it in
the "General" section > "Start TrekMe on".


### Download folder

By default, TrekMe stores everything on the internal memory. But if you have an SD card, **and** it's
mounted as **portable storage**, you can use it to store some of your maps.

**Beware**

Whatever the Android version, all maps stored on the SD card are deleted if TrekMe is uninstalled
(Android enforces this).
See the [Save your maps](#save-your-maps) section to learn how to work around this.

In the "Root folder" section > "Selected folder", you can choose between "Internal memory" and
"SD card" if you have an SD card. Otherwise, you can only use the internal memory.

<p align="center">
<img src="doc/images/android/download-dir-en.jpg" width="300">
</p>

On the SD card, maps are stored in the folder
`Android/data/com.peterlaurence.trekme/files/maps`.

Once the folder is changed, your next map download will use it. But existing maps aren't moved.

### Rotation mode

You can choose between three rotation modes:

* None (the default)
* Rotate only when showing orientation
* Free

*Rotate only when showing orientation*

In this mode, the map rotates along with your device's orientation *if* you enable orientation display
(while viewing a map, top-right menu > Show orientation).
When orientation display is enabled, a small compass also appears at the bottom right, whose red
needle points North. You can temporarily disable map rotation at any time by disabling orientation
display. The map then aligns to the North and the compass disappears. Note that in this mode, pressing
the compass has no effect.
For example:

<p align="center">
<img src="doc/images/android/rotation-oriented-en.jpg" width="300">
</p>

*Free*

In this mode, you can rotate the map freely. The compass is always displayed, and pressing it aligns
the map to the North. You can also show or hide orientation, without any effect on the map's
alignment.

## Save your maps

Starting from Android 10, all maps (whether on the internal memory or on an SD card) are deleted when
TrekMe is uninstalled. So it's highly recommended to use TrekMe's built-in backup feature. It lets you
restore your maps if you change phones, for example.

To create an archive, long press the map in the map list (or use the top-right menu >
"Show map options", then the map's three dots), then choose "Edit".

In the map settings, "Map" section, press the "Save" button.
A message then explains that you need to choose the folder on your phone where the archive will be
created. You can choose any folder, or create a new one and name it "TrekMe_backups", for example.
If you continue, the archive is created and you can follow the progress in the phone's notification
area. Stay in TrekMe during the backup: if you leave the app, it may be paused until you come back.

An archive contains everything related to the map (calibration, markers, landmarks, etc.), except
tracks. To keep your tracks, share them in GPX format from the Tracks tab.

Once archived, a map can be restored with the [archive import](#import-an-archive) feature.

## Map sharing

A map is sometimes large and takes a long time to download. When a friend also has TrekMe, you can
send them one of your maps directly. This works over Wifi, even without a router or hotspot nearby:
the two devices communicate directly, so the other device must enable its Wifi too. Make sure Wifi
stays enabled, and keep the two devices relatively close (even though some transfers have succeeded
with several meters between the devices, experience shows that the closer they are, the lower the
risk of error).
Important: location must be enabled on both devices during the procedure.

In the Maps tab, open the top-right menu of the map list, then "Receive or send". There's a button
to receive a map, and another one to send. When you choose to receive, the screen shows that it's
waiting for a map. The two devices then try to establish a connection. This step can take several
minutes, so be patient.
Meanwhile, your friend uses the send button, then chooses the map to send.

When the connection is established, the transfer starts and you can see its progress in real time.
If everything goes well, the transfer completes and a gorgeous emoticon tells you so. Otherwise, and
especially if the transfer got interrupted, a new attempt may succeed (Wifi isn't 100% reliable).

If the two devices really take too long to connect and start the transfer (more than 5 min), try
stopping and restarting the reception and the sending. As a last resort, reboot both devices and try
again.
