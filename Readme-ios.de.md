<p align="center">
<img src="logo/app_name.png"/>
</p>

## <a id="summary"></a>Übersicht

1. [Überblick](#überblick)
2. [Funktionsübersicht](#funktionsübersicht)
3. [Karten](#karten)
   * [Eine Karte herunterladen](#eine-karte-herunterladen)
   * [Ein Archiv importieren](#ein-archiv-importieren)
4. [Funktionen](#funktionen)
   * [Eine Entfernung messen](#eine-entfernung-messen)
   * [Die Geschwindigkeit anzeigen](#die-geschwindigkeit-anzeigen)
   * [Eine Markierung hinzufügen](#markierungen-hinzufügen)
   * [Einen Orientierungspunkt hinzufügen](#orientierungspunkte-hinzufügen)
   * [Ansicht auf aktuellen Standort sperren](#ansicht-auf-aktuellen-standort-sperren)
   * [Eine Aufzeichnung in Echtzeit visualisieren](#eine-aufzeichnung-in-echtzeit-visualisieren)
   * [Eine GPX-Strecke importieren](#eine-gpx-strecke-importieren)
   * [GPX-Aufzeichnung](#gpx-aufzeichnung)
   * [Einer Strecke folgen](#einer-strecke-folgen)
5. [Einstellungen](#einstellungen)
   * [Mit der letzten Karte starten](#mit-der-letzten-karte-starten)
   * [Rotationsmodus](#rotationsmodus)
6. [Ihre Karten speichern](#ihre-karten-speichern)
7. [Kontakt](#kontakt)


## Überblick

TrekMe ist eine App für iPhone und iPad, mit der Sie Ihre Position auf einer topografischen Karte
sehen, ohne eine Internetverbindung zu benötigen (außer zu Hause, beim Erstellen der Karte). Sie
können Karten von IGN (Frankreich, Belgien und Spanien), USGS, Swiss Topo, Ordnance Survey und
OpenStreetMap herunterladen.

TrekMe ist darauf ausgelegt, wenig Ressourcen zu verbrauchen, um während einer Wanderung die
*Akkulaufzeit zu maximieren*. Die App läuft außerdem insgesamt sehr flüssig.

Die App ist in vier Tabs unten auf dem Bildschirm gegliedert: Karten (Ihre Karten), Strecken,
Einstellungen und Premium. Eine Karte öffnet sich im Vollbild über den Tabs: Um dorthin
zurückzukehren, wo Sie sie geöffnet haben, verwenden Sie die Schaltfläche zum Schließen oben links
auf der Karte.

Wenn TrekMe zum ersten Mal Ihre Position benötigt, bittet iOS Sie um die Erlaubnis, darauf
zuzugreifen. Wählen Sie "Beim Verwenden der App erlauben": Das genügt für alle Funktionen, auch für
die [GPX-Aufzeichnung](#gpx-aufzeichnung) und die [Streckenverfolgung](#einer-strecke-folgen) bei
gesperrtem Bildschirm. Falls Sie abgelehnt haben, können Sie das jederzeit in der App "Einstellungen"
ändern: Öffnen Sie die Einstellungen von TrekMe und dann "Standort". Lassen Sie außerdem
"Genauer Standort" aktiviert: Ohne diese Option ist Ihre Position nur ungefähr.

## Funktionsübersicht

* Kartenerstellung in der App:
    - IGN Frankreich (erfordert TrekMe Pro)
    - Swiss Topo
    - USA: USGS
    - IGN Spanien
    - IGN Belgien
    - Vereinigtes Königreich: Ordnance Survey
    - OpenStreetMap
* Markierungen (optional mit Kommentaren und Fotos)
* GPX: Import und Aufzeichnung von Strecken
* Orientierungsanzeige
* Geschwindigkeitsanzeige
* Entfernungsanzeige (Luftlinie)
* Ansicht auf den aktuellen Standort sperren


Einige Funktionen erfordern ein Premium-Abonnement, erhältlich im Tab "Premium":

* Erstellen Sie beliebig viele Ordner, um Ihre Strecken zu organisieren
* Keine Begrenzung der Kartengröße
* Fügen Sie Signal-Sender hinzu, um gewarnt zu werden, wenn Sie sich bestimmten Orten auf der Karte nähern
* … und mehr

## Karten

### Eine Karte herunterladen

Eine Karte wird von einer Kartenquelle (einem Anbieter) heruntergeladen. Die App "Karten" ist ein
bekanntes Beispiel dafür, aber ihre Karten sind zum Wandern nicht ideal.

Die nationalen Vermessungsämter liefern dafür viel bessere Karten. Swiss Topo deckt zum Beispiel die
Schweiz ab, USGS die USA und IGN ganz Frankreich einschließlich der Überseegebiete (Guadeloupe,
Martinique, Réunion, Tahiti usw.). Nicht jedes Land hat allerdings einen solchen Dienst. Anderswo
bietet OpenStreetMap eine weltweite Abdeckung, und OpenStreetMap HD eine deutlich bessere Qualität.

Einige Anbieter erfordern ein Abonnement: derzeit nur IGN Frankreich (TrekMe Pro) und OpenStreetMap
HD (TrekMe Plus oder Pro). Bei den anderen Anbietern ist der Download bis zu einer bestimmten
Kartengröße kostenlos.

Tippen Sie im Tab "Karten" auf die Schaltfläche "+" oben rechts in der Kartenliste. Die
Kartenerstellung öffnet sich im Vollbild: Zum Verlassen verwenden Sie die Schaltfläche zum Schließen
oben links.

Die Karte öffnet sich auf dem zuletzt angezeigten Bereich (beim ersten Mal wird sie auf Ihre Position
zentriert). Mit der Schaltfläche oben rechts können Sie die Kartenebene wechseln:

<p align="center">
<img src="doc/images/ios/map-creation-de.jpg" width="300">
</p>

Die meisten Anbieter decken nur einen Teil der Welt ab. Mit Ausnahme von OpenStreetMap, das die ganze
Welt abdeckt, deckt USGS zum Beispiel nur die USA ab, IGN Spanien nur Spanien usw.

Sie können dann zoomen und die Karte zum gewünschten Bereich verschieben.

Wenn manuelles Zoomen nicht der einfachste Weg ist, um Ihren Bereich zu finden, gibt es drei weitere
Möglichkeiten:

- Mit der Standort-Schaltfläche oben auf dem Bildschirm auf Ihre Position zentrieren.
- Mit der Suchschaltfläche nach einem bestimmten Ort suchen.
- Eine GPX-Strecke importieren. Öffnen Sie dazu das Menü oben rechts (die drei Punkte) und wählen Sie
"GPX-Datei importieren". Die Strecke wird auch zur Karte hinzugefügt, sobald diese heruntergeladen ist.
Für IGN Frankreich können Sie über dieses Menü auch Ebenen überlagern ("Überlagerungsebenen").

Wenn Sie den richtigen Bereich gefunden haben, passen Sie bei Bedarf die Position der beiden blauen
Kreise an: Sie legen den herunterzuladenden Bereich fest. Drücken Sie dann unten auf dem Bildschirm
auf "Bestätigen". Daraufhin erscheint ein Menü, über das Sie den Download starten:

<p align="center">
<img src="doc/images/ios/map-configuration-de.jpg" width="300">
</p>

Kartenanbieter bieten verschiedene Zoomstufen an, von 1 (die ganze Erde) bis 18 (eine sehr
detaillierte Karte).
In den meisten Fällen brauchen Sie die Stufen 1 bis 10 nicht, und Stufe 17 ist selten nötig.
Sofern Sie nicht genau wissen, was Sie tun, sollten Sie die Standardeinstellungen beibehalten,
insbesondere für die minimale Stufe.

Die Anzahl der herunterzuladenden Kacheln hängt direkt von der Größe des Bereichs und von der
minimalen und maximalen Zoomstufe ab. Je niedriger die minimale und je höher die maximale Stufe, desto
mehr muss heruntergeladen werden. Am einfachsten ist es daher, den herunterzuladenden Bereich
anzupassen.
Die geschätzte Kartengröße in MB zeigt das an.
Beachten Sie, dass das Herunterladen von mehreren hundert MB Stunden dauern kann. Es wird daher
dringend empfohlen, nur den Bereich auszuwählen, den Sie brauchen.

Wenn alles passt, drücken Sie auf "Herunterladen". Der Download beginnt, und Sie können seinen
Fortschritt oben in der Kartenliste verfolgen, wo Sie ihn über eine Schaltfläche auch abbrechen
können.

Anders als eine GPX-Aufzeichnung läuft der Download nicht im Hintergrund weiter: Lassen Sie TrekMe bis
zum Ende geöffnet und den Bildschirm eingeschaltet. Wenn Sie zu einer anderen App wechseln oder sich
der Bildschirm sperrt, bricht der Download kurz darauf ab und die Karte bleibt unvollständig (siehe
[Einen unterbrochenen Download fortsetzen](#einen-unterbrochenen-download-fortsetzen)).

Wenn der Download abgeschlossen ist, informiert Sie eine Meldung darüber, und eine neue Karte steht in
der Kartenliste bereit.
Sie können ihr ein Vorschaubild geben, das in der Kartenliste erscheint. Drücken Sie dazu in der
Kartenliste lange auf die Karte und wählen Sie im angezeigten Menü "Vorschaubild ändern".

#### Einen unterbrochenen Download fortsetzen

Wenn ein Karten-Download unterbrochen wird (manuell oder zum Beispiel, weil Sie TrekMe während des
Downloads verlassen haben), ist die Karte unvollständig. Die Kartenliste zeigt das an:

<p align="center">
<img src="doc/images/ios/download-aborted-de.jpg" width="150">
</p>

Innerhalb von 24 Stunden nach Beginn des Downloads bietet TrekMe Ihnen in der Kartenliste an, ihn
fortzusetzen. Außerdem bietet TrekMe beim Öffnen einer unvollständigen Karte an, sie zu reparieren
(das geht auch in den Karteneinstellungen mit "Analysieren & reparieren"): Dabei werden nur die
fehlenden Teile der Karte heruntergeladen.
Die Reparatur ist in den ersten 30 Tagen nach dem Download der Karte kostenlos. Danach erfordert sie
TrekMe Plus oder Pro.


### Ein Archiv importieren

Ein Archiv ist eine ZIP-Datei, die mit der [Sicherungsfunktion](#ihre-karten-speichern) erstellt
wurde, von Ihnen oder von jemand anderem. Um es zu importieren, gehen Sie zum Tab "Karten"
und dann ins Menü oben rechts in der Kartenliste > "Kartenarchiv importieren".
Drücken Sie dann auf die Schaltfläche "Archivordner auswählen" in der Mitte des Bildschirms.
Navigieren Sie zu dem Ordner, der das oder die Archive enthält, und wählen Sie ihn aus. TrekMe listet
dann die erkannten Archive auf, die Sie einzeln importieren können.
Das Archiv muss in einem Ordner liegen, auf den Sie über die App "Dateien" zugreifen können: Wenn
Ihnen jemand das Archiv geschickt hat (zum Beispiel per E-Mail), speichern Sie es zuerst in "Dateien".


## Funktionen

### Eine Entfernung messen

Es gibt zwei Möglichkeiten, in TrekMe eine Entfernung zu messen:

*Luftlinie*

Während eine Karte angezeigt wird, ist dies eine Option im Menü oben rechts: "Entfernung messen".
Passen Sie die Messung an, indem Sie die beiden blauen Kreise verschieben.

<p align="center">
<img src="doc/images/ios/distance-de.jpg" width="300">
</p>

*Entlang einer Strecke*

Wenn Sie beim Wandern einer Strecke folgen, ist es manchmal praktisch, die Entfernung zwischen zwei
Punkten der Strecke zu kennen. So können Sie zum Beispiel die verbleibende Entfernung zu einem
bestimmten Punkt ermitteln und abschätzen, ob Ihre Zeit für den Hin- und Rückweg reicht.

Dieser Modus wird in den Optionen einer Strecke ein- und ausgeschaltet: Tippen Sie auf die Strecke
und aktivieren Sie dann im Menü (die drei Punkte) des eingeblendeten Panels
"Entfernung auf der Strecke".
Daraufhin erscheinen zwei blaue Kreise auf der Strecke. Der Abschnitt der Strecke zwischen den beiden
Kreisen wird rot hervorgehoben, und seine Länge wird angezeigt:

<p align="center">
<img src="doc/images/ios/dist-on-track-de.jpg" width="300">
</p>

Die Entfernung berücksichtigt die Höhenunterschiede *nur*, wenn die Strecke für jeden Punkt Höhendaten
enthält.

### Die Geschwindigkeit anzeigen

Während eine Karte angezeigt wird, ist dies eine Option im Menü oben rechts:
"Geschwindigkeit anzeigen".
Die Geschwindigkeit erscheint nach einigen Sekunden.

<p align="center">
<img src="doc/images/ios/speed-de.jpg" width="300">
</p>

### Markierungen hinzufügen

Verwenden Sie die Schaltfläche "+" oben rechts und wählen Sie dann "Markierung".
Eine neue Markierung erscheint in der Mitte des Bildschirms, etwa so:

<p align="center">
<img src="doc/images/ios/new-marker-de.jpg" width="300">
</p>

Der blaue Kreis zeigt an, dass die Markierung verschoben werden kann. Drücken Sie dazu in den blauen
Bereich und ziehen Sie die Markierung an die gewünschte Stelle.
Wenn Sie mit ihrer Position zufrieden sind, tippen Sie einmal auf den blauen Kreis. Die Markierung
ist nun an ihrem Platz fixiert.

Wenn Sie auf die Markierung tippen, erscheint ein Popup wie dieses:

<p align="center">
<img src="doc/images/ios/marker-popup-de.jpg" width="300">
</p>

Von dort aus können Sie:

* Die Route zur Markierung in der App "Karten" anzeigen (Symbol oben rechts)
* Die Markierung bearbeiten (ihren Namen ändern, einen Kommentar oder ein Foto hinzufügen)
* Die Markierung verschieben (der blaue Kreis erscheint wieder, sie kann also verschoben werden)
* Die Markierung löschen


### Orientierungspunkte hinzufügen

Ein Orientierungspunkt ist eine besondere Markierung. Zwischen Ihrer aktuellen Position und dem
Orientierungspunkt wird eine violette Linie gezeichnet, zusammen mit der Entfernung dazwischen. So
können Sie sich ein entferntes Ziel setzen und dessen Richtung immer auf dem Bildschirm sehen.
Um einen Orientierungspunkt hinzuzufügen, verwenden Sie dieselbe Schaltfläche wie für Markierungen
und wählen Sie dann "Orientierungspunkt".

<p align="center">
<img src="doc/images/ios/landmark-1-de.jpg" width="300">
</p>

Meist zeigt man gleichzeitig auch die Orientierung an. Sie können auch mehrere Orientierungspunkte
hinzufügen:

<p align="center">
<img src="doc/images/ios/landmark-2-de.jpg" width="300">
</p>

### Ansicht auf aktuellen Standort sperren

Manchmal möchten Sie, dass die Ansicht auf Ihre Position zentriert bleibt (damit der blaue Punkt den
Bildschirm nie verlässt). Sperren Sie dazu die Ansicht auf Ihre Position: Aktivieren Sie im Menü
oben rechts "Auf Position sperren". In diesem Modus bewegt sich die Ansicht jedes Mal, wenn die App
Ihre Position erhält (standardmäßig alle 5 m, die Sie zurücklegen), und der blaue Punkt bleibt in der
Mitte.

### Eine Aufzeichnung in Echtzeit visualisieren

Wenn Sie eine [GPX-Aufzeichnung](#gpx-aufzeichnung) starten, wird die laufende Aufzeichnung
standardmäßig als orangefarbene Strecke auf Ihrer Karte angezeigt.
Das funktioniert nur bei Karten, die den Bereich abdecken, in dem Sie sich während der Aufzeichnung
befinden.

Auch wenn Sie zu einer anderen App wechseln oder den Bildschirm sperren, finden Sie die Live-Strecke
auf Ihrer Karte wieder, solange die Aufzeichnung läuft.

<p align="center">
<img src="doc/images/ios/live-route-de.jpg" width="300">
</p>

### Eine GPX-Strecke importieren

Es gibt zwei Möglichkeiten, eine GPX-Datei zu importieren: Entweder Sie importieren die Strecke in
eine Karte (Methode 1) oder in alle Karten, die die Strecke anzeigen können (Methode 2).

#### Methode 1: In eine Karte importieren

Während Sie eine Karte ansehen, öffnen Sie das Menü oben rechts und wählen Sie "Strecken verwalten".
Sie gelangen zum Bildschirm der Streckenverwaltung. Verwenden Sie dort die Schaltfläche
"GPX-Datei importieren" unten rechts.

#### Methode 2: In alle Karten importieren

Verwenden Sie im Tab "Strecken" die Schaltfläche "+" oben rechts auf dem Bildschirm
und dann "GPX-Dateien importieren".

Wählen Sie dann die zu importierende(n) GPX-Datei(en) aus. Die Strecken werden in alle Karten
importiert, die sie anzeigen können.

### GPX-Aufzeichnung

Sie können Ihre Route im GPX-Format aufzeichnen. Sobald die Aufzeichnung beendet ist, erscheint die
Strecke im Tab "Strecken" und wird automatisch zu den Karten hinzugefügt, die sie abdecken.

Eine GPX-Aufzeichnung kann von jeder Karte aus mit der Schaltfläche unten links gestartet werden:

<p align="center">
<img src="doc/images/ios/recording-button-de.jpg" width="300">
</p>

Tippen Sie einmal auf die Schaltfläche, um eine Aufzeichnung zu starten, und noch einmal, um sie zu
stoppen. Während der Aufzeichnung erscheint darunter eine Pause-Schaltfläche, und unten auf dem
Bildschirm werden Entfernung, Auf- und Abstieg sowie Dauer angezeigt.
Die Aufzeichnung läuft weiter, auch wenn Sie zu einer anderen App wechseln oder den Bildschirm
sperren: iOS zeigt das mit einer blauen Anzeige oben auf dem Bildschirm an. Die Standortberechtigung
"Beim Verwenden der App" genügt dafür, denn eine laufende Aufzeichnung zählt als Nutzung der App.

Erzwingen Sie jedoch während einer Aufzeichnung nicht das Beenden von TrekMe (indem Sie die App im
App-Umschalter nach oben wischen): Dadurch wird die Aufzeichnung abgebrochen.

### Einer Strecke folgen

Manchmal möchte man das Telefon so wenig wie möglich benutzen. Dann riskiert man aber, einen falschen
Weg einzuschlagen und es erst recht spät zu bemerken, was die Wanderung deutlich verlängern kann.

Um das zu vermeiden, warnt Sie die Streckenverfolgung, wenn Sie sich mehr als 50 m von einer Strecke
entfernen (dieser Schwellenwert lässt sich in den Einstellungen ändern). Diese Funktion ist nur mit
den Premium-Angeboten verfügbar.
Die Streckenverfolgung wird von einer Karte aus gestartet, im Menü oben rechts >
"Einer Strecke folgen":

<p align="center">
<img src="doc/images/ios/track-follow-de.jpg" width="300">
</p>

Wählen Sie dann die zu verfolgende Strecke aus, indem Sie sie auf der Karte antippen. Die ausgewählte
Strecke erhält daraufhin einen dünnen schwarzen Rand.

<p align="center">
<img src="doc/images/ios/track-follow-selected-de.jpg" width="300">
</p>

Die Streckenverfolgung läuft weiter, auch wenn Sie zu einer anderen App wechseln oder den Bildschirm
sperren, sofern:
- TrekMe auf Ihren Standort zugreifen darf ("Beim Verwenden der App" genügt)
- die Ortungsdienste auf dem Gerät aktiviert sind (Einstellungen > Datenschutz & Sicherheit >
  Ortungsdienste)
- Sie das Beenden von TrekMe nicht erzwingen

Wenn Sie sich von der Strecke entfernen, spielt TrekMe einen Ton ab, lässt das Gerät vibrieren und
zeigt eine Mitteilung an. Der Ton wird auch im Stummmodus abgespielt, mit der Medienlautstärke (Musik,
Videos): Achten Sie darauf, dass diese nicht auf null steht. Wenn TrekMe keine Mitteilungen senden
darf, hören Sie die Warnung zwar, aber das Gerät vibriert nicht, und die Warnung erscheint nicht auf
dem Sperrbildschirm. Sie können Mitteilungen in der App "Einstellungen" erlauben: Öffnen Sie die
Einstellungen von TrekMe und dann "Mitteilungen".


## Einstellungen

Die Einstellungen von TrekMe finden Sie im Tab "Einstellungen".

### Mit der letzten Karte starten

Standardmäßig startet TrekMe mit der Kartenliste. Sie können aber auch mit der zuletzt angezeigten
Karte starten: Stellen Sie das im Abschnitt "Allgemein" > "TrekMe starten mit" ein.


### Rotationsmodus

Sie können zwischen drei Rotationsmodi wählen:

* Keine (Standard)
* Nur bei Anzeige der Ausrichtung drehen
* Frei

*Nur bei Anzeige der Ausrichtung drehen*

In diesem Modus dreht sich die Karte mit der Ausrichtung Ihres Geräts, *wenn* Sie die
Orientierungsanzeige aktivieren (während eine Karte angezeigt wird, Menü oben rechts >
Orientierung anzeigen).
Wenn die Orientierungsanzeige aktiviert ist, erscheint außerdem unten rechts ein kleiner Kompass,
dessen rote Nadel nach Norden zeigt. Sie können die Drehung der Karte jederzeit vorübergehend
ausschalten, indem Sie die Orientierungsanzeige deaktivieren. Die Karte richtet sich dann nach Norden
aus und der Kompass verschwindet. Beachten Sie, dass das Antippen des Kompasses in diesem Modus keine
Wirkung hat.
Zum Beispiel:

<p align="center">
<img src="doc/images/ios/rotation-oriented-de.jpg" width="300">
</p>

*Frei*

In diesem Modus können Sie die Karte beliebig drehen. Der Kompass wird immer angezeigt, und durch
Antippen wird die Karte nach Norden ausgerichtet. Sie können die Orientierung auch ein- oder
ausblenden, ohne dass sich das auf die Ausrichtung der Karte auswirkt.

## Ihre Karten speichern

Alle Karten werden gelöscht, wenn TrekMe von Ihrem Gerät entfernt wird. Sie sind auch nicht Teil der
Gerätebackups (iCloud oder Computer), da sie viel Speicherplatz belegen: Wenn Sie Ihr Gerät
wiederherstellen oder ein neues Gerät aus einem Backup einrichten, sind sie nicht mehr da. Es wird
daher dringend empfohlen, die integrierte Sicherungsfunktion von TrekMe zu verwenden. So können Sie
Ihre Karten zum Beispiel bei einem Telefonwechsel wiederherstellen.

Um ein Archiv zu erstellen, drücken Sie in der Kartenliste lange auf die Karte (oder verwenden Sie
das Menü oben rechts > "Karten-Optionen anzeigen" und dann die drei Punkte der Karte) und wählen Sie
dann "Bearbeiten".

Drücken Sie in den Karteneinstellungen im Abschnitt "Karte" auf die Schaltfläche "Speichern".
Eine Meldung erklärt Ihnen dann, dass Sie den Ordner auswählen müssen, in dem das Archiv erstellt
wird. Sie können einen beliebigen Ordner wählen oder einen neuen erstellen und ihn zum Beispiel
"TrekMe_Sicherungen" nennen.
Wenn Sie fortfahren, wird das Archiv erstellt, und Sie können den Fortschritt in den
Karteneinstellungen verfolgen. Bleiben Sie während der Sicherung in TrekMe: Wenn Sie die App
verlassen, kann die Sicherung bis zu Ihrer Rückkehr angehalten werden.

Ein Archiv enthält alles, was zur Karte gehört (Kalibrierung, Markierungen, Orientierungspunkte usw.),
außer den Strecken. Die Strecken sind dagegen Teil der Gerätebackups. Sie können sie außerdem im
GPX-Format vom Tab "Strecken" aus teilen.

Nach der Archivierung kann eine Karte mit der Funktion [Archiv importieren](#ein-archiv-importieren)
wiederhergestellt werden.

## Kontakt

Bei Fragen, Problemen oder Vorschlägen schreiben Sie an [plr.devs@gmail.com](mailto:plr.devs@gmail.com).
