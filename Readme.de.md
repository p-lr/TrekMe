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
   * [Download-Ordner](#download-ordner)
   * [Rotationsmodus](#rotationsmodus)
6. [Ihre Karten speichern](#ihre-karten-speichern)
7. [Kartenfreigabe](#kartenfreigabe)
8. [Was soll ich tun, wenn...](doc/troubleshoot/troubleshoot.de.md)


## Überblick

TrekMe ist eine Android-App, mit der Sie Ihre Position auf einer topografischen Karte sehen, ohne eine
Internetverbindung zu benötigen (außer zu Hause, beim Erstellen der Karte). Sie können Karten von IGN
(Frankreich, Belgien und Spanien), USGS, Swiss Topo, Ordnance Survey und OpenStreetMap herunterladen.

TrekMe ist darauf ausgelegt, wenig Ressourcen zu verbrauchen, um während einer Wanderung die
*Akkulaufzeit zu maximieren*. Die App läuft außerdem insgesamt sehr flüssig.

Die App ist in vier Tabs unten auf dem Bildschirm gegliedert: Karten (Ihre Karten), Strecken,
Einstellungen und Premium. Eine Karte öffnet sich im Vollbild über den Tabs: Um dorthin
zurückzukehren, wo Sie sie geöffnet haben, verwenden Sie die Schaltfläche zum Schließen oben links
auf der Karte (oder die Zurück-Geste).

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

Eine Karte wird von einer Kartenquelle (einem Anbieter) heruntergeladen. Google Maps ist ein
bekanntes Beispiel, aber seine Karten sind zum Wandern nicht ideal.

Die nationalen Vermessungsämter liefern dafür viel bessere Karten. Swiss Topo deckt zum Beispiel die
Schweiz ab, USGS die USA und IGN ganz Frankreich einschließlich der Überseegebiete (Guadeloupe,
Martinique, Réunion, Tahiti usw.). Nicht jedes Land hat allerdings einen solchen Dienst. Anderswo
bietet OpenStreetMap eine weltweite Abdeckung, und OpenStreetMap HD eine deutlich bessere Qualität.

Einige Anbieter erfordern ein Abonnement: derzeit nur IGN Frankreich (TrekMe Pro) und OpenStreetMap
HD (TrekMe Plus oder Pro). Bei den anderen Anbietern ist der Download bis zu einer bestimmten
Kartengröße kostenlos.

Tippen Sie im Tab "Karten" auf die Schaltfläche "+" unten rechts in der Kartenliste. Die
Kartenerstellung öffnet sich im Vollbild: Zum Verlassen verwenden Sie die Schaltfläche zum Schließen
oben links.

Die Karte öffnet sich auf dem zuletzt angezeigten Bereich (beim ersten Mal wird sie auf Ihre Position
zentriert). Mit der Schaltfläche oben rechts können Sie die Kartenebene wechseln:

<p align="center">
<img src="doc/images/android/map-creation-de.jpg" width="300">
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
<img src="doc/images/android/map-configuration-de.jpg" width="300">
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

Wenn alles passt, drücken Sie auf "Herunterladen". Ein Download-Dienst wird gestartet, und eine
Benachrichtigung informiert Sie darüber. Im Benachrichtigungsbereich Ihres Telefons können Sie:

* Den Fortschritt des Downloads sehen
* Den Download abbrechen

Wenn der Download abgeschlossen ist, erhalten Sie eine Benachrichtigung, und eine neue Karte steht in
der Kartenliste bereit.
Sie können ihr ein Vorschaubild geben, das in der Kartenliste erscheint. Drücken Sie dazu in der
Kartenliste lange auf die Karte und wählen Sie im angezeigten Menü "Vorschaubild ändern".

#### Einen unterbrochenen Download fortsetzen

Wenn ein Karten-Download unterbrochen wird (manuell oder zum Beispiel durch Ausschalten des Geräts),
ist die Karte unvollständig. Die Kartenliste zeigt das an:

<p align="center">
<img src="doc/images/android/download-aborted-de.jpg" width="150">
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


## Funktionen

### Eine Entfernung messen

Es gibt zwei Möglichkeiten, in TrekMe eine Entfernung zu messen:

*Luftlinie*

Während eine Karte angezeigt wird, ist dies eine Option im Menü oben rechts: "Entfernung messen".
Passen Sie die Messung an, indem Sie die beiden blauen Kreise verschieben.

<p align="center">
<img src="doc/images/android/distance-de.jpg" width="300">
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
<img src="doc/images/android/dist-on-track-de.jpg" width="300">
</p>

Die Entfernung berücksichtigt die Höhenunterschiede *nur*, wenn die Strecke für jeden Punkt Höhendaten
enthält.

### Die Geschwindigkeit anzeigen

Während eine Karte angezeigt wird, ist dies eine Option im Menü oben rechts:
"Geschwindigkeit anzeigen".
Die Geschwindigkeit erscheint nach einigen Sekunden.

<p align="center">
<img src="doc/images/android/speed-de.jpg" width="300">
</p>

### Markierungen hinzufügen

Verwenden Sie die Hinzufügen-Schaltfläche oben rechts (die Markierung mit einem "+") und wählen Sie
dann "Markierung".
Eine neue Markierung erscheint in der Mitte des Bildschirms, etwa so:

<p align="center">
<img src="doc/images/android/new-marker-de.jpg" width="300">
</p>

Der blaue Kreis zeigt an, dass die Markierung verschoben werden kann. Drücken Sie dazu in den blauen
Bereich und ziehen Sie die Markierung an die gewünschte Stelle.
Wenn Sie mit ihrer Position zufrieden sind, tippen Sie einmal auf den blauen Kreis. Die Markierung
ist nun an ihrem Platz fixiert.

Wenn Sie auf die Markierung tippen, erscheint ein Popup wie dieses:

<p align="center">
<img src="doc/images/android/marker-popup-de.jpg" width="300">
</p>

Von dort aus können Sie:

* Mit Google Maps zur Markierung navigieren (Symbol oben rechts)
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
<img src="doc/images/android/landmark-1-de.jpg" width="300">
</p>

Meist zeigt man gleichzeitig auch die Orientierung an. Sie können auch mehrere Orientierungspunkte
hinzufügen:

<p align="center">
<img src="doc/images/android/landmark-2-de.jpg" width="300">
</p>

### Ansicht auf aktuellen Standort sperren

Manchmal möchten Sie, dass die Ansicht auf Ihre Position zentriert bleibt (damit der blaue Punkt den
Bildschirm nie verlässt). Sperren Sie dazu die Ansicht auf Ihre Position: Aktivieren Sie im Menü
oben rechts "Auf Position sperren". In diesem Modus bewegt sich die Ansicht jedes Mal, wenn die App
Ihre Position erhält (standardmäßig alle 4 Sekunden), und der blaue Punkt bleibt in der Mitte.

### Eine Aufzeichnung in Echtzeit visualisieren

Wenn Sie eine [GPX-Aufzeichnung](#gpx-aufzeichnung) starten, wird die laufende Aufzeichnung
standardmäßig als orangefarbene Strecke auf Ihrer Karte angezeigt.
Das funktioniert nur bei Karten, die den Bereich abdecken, in dem Sie sich während der Aufzeichnung
befinden.

Auch wenn Sie TrekMe verlassen, finden Sie die Live-Strecke bei Ihrer Rückkehr auf Ihrer Karte
wieder, solange die Aufzeichnung läuft.

<p align="center">
<img src="doc/images/android/live-route-de.jpg" width="300">
</p>

### Eine GPX-Strecke importieren

Es gibt zwei Möglichkeiten, eine GPX-Datei zu importieren: Entweder Sie importieren die Strecke in
eine Karte (Methode 1) oder in alle Karten, die die Strecke anzeigen können (Methode 2).

#### Methode 1: In eine Karte importieren

Während Sie eine Karte ansehen, öffnen Sie das Menü oben rechts und wählen Sie "Strecken verwalten".
Sie gelangen zum Bildschirm der Streckenverwaltung. Verwenden Sie dort die Schaltfläche
"GPX-Datei importieren" unten rechts.

#### Methode 2: In alle Karten importieren

Verwenden Sie im Tab "Strecken" die Schaltfläche "+" unten rechts auf dem Bildschirm
und dann "GPX-Dateien importieren".

Wählen Sie dann die zu importierende(n) GPX-Datei(en) aus. Die Strecken werden in alle Karten
importiert, die sie anzeigen können.

### GPX-Aufzeichnung

Sie können Ihre Route im GPX-Format aufzeichnen. Sobald die Aufzeichnung beendet ist, erscheint die
Strecke im Tab "Strecken" und wird automatisch zu den Karten hinzugefügt, die sie abdecken.

Eine GPX-Aufzeichnung kann von jeder Karte aus mit der Schaltfläche unten links gestartet werden:

<p align="center">
<img src="doc/images/android/recording-button-de.jpg" width="300">
</p>

Tippen Sie einmal auf die Schaltfläche, um eine Aufzeichnung zu starten, und noch einmal, um sie zu
stoppen. Während der Aufzeichnung erscheint darunter eine Pause-Schaltfläche, und unten auf dem
Bildschirm werden Entfernung, Auf- und Abstieg sowie Dauer angezeigt.
Während der Aufzeichnung läuft ein eigener Dienst, auch wenn Sie TrekMe verlassen.
Wenn Sie Android 10 oder höher haben, stellen Sie sicher, dass:

- die Standortberechtigung für TrekMe auf "Immer zulassen" eingestellt ist und nicht nur während der Nutzung der App.
- die Akku-Optimierung für TrekMe deaktiviert ist.

Andernfalls werden möglicherweise einige Punkte nicht aufgezeichnet, und auf der Strecke erscheinen
gerade Linien.

### Einer Strecke folgen

Manchmal möchte man das Telefon so wenig wie möglich benutzen. Dann riskiert man aber, einen falschen
Weg einzuschlagen und es erst recht spät zu bemerken, was die Wanderung deutlich verlängern kann.

Um das zu vermeiden, warnt Sie die Streckenverfolgung, wenn Sie sich mehr als 50 m von einer Strecke
entfernen (dieser Schwellenwert lässt sich in den Einstellungen ändern). Diese Funktion ist nur mit
den Premium-Angeboten verfügbar.
Die Streckenverfolgung wird von einer Karte aus gestartet, im Menü oben rechts >
"Einer Strecke folgen":

<p align="center">
<img src="doc/images/android/track-follow-de.jpg" width="300">
</p>

Wählen Sie dann die zu verfolgende Strecke aus, indem Sie sie auf der Karte antippen. Die ausgewählte
Strecke erhält daraufhin einen dünnen schwarzen Rand.

<p align="center">
<img src="doc/images/android/track-follow-selected-de.jpg" width="300">
</p>

Die Streckenverfolgung läuft als Hintergrunddienst. Dieser Dienst funktioniert nur, wenn alle
folgenden Bedingungen erfüllt sind:
- Die Akku-Optimierung ist für TrekMe deaktiviert
- Die Standortberechtigung ist auf "Immer zulassen" eingestellt
- Der Standort ist auf dem Gerät aktiviert


## Einstellungen

Die Einstellungen von TrekMe finden Sie im Tab "Einstellungen".

### Mit der letzten Karte starten

Standardmäßig startet TrekMe mit der Kartenliste. Sie können aber auch mit der zuletzt angezeigten
Karte starten: Stellen Sie das im Abschnitt "Allgemein" > "TrekMe starten mit" ein.


### Download-Ordner

Standardmäßig speichert TrekMe alles im internen Speicher. Wenn Sie jedoch eine SD-Karte haben
**und** diese als **mobiler Speicher** eingebunden ist, können Sie sie zum Speichern einiger Ihrer
Karten verwenden.

**Achtung**

Unabhängig von der Android-Version werden alle auf der SD-Karte gespeicherten Karten gelöscht, wenn
TrekMe deinstalliert wird (das erzwingt Android).
Im Abschnitt [Ihre Karten speichern](#ihre-karten-speichern) erfahren Sie, wie Sie das umgehen
können.

Im Abschnitt "Stammordner" > "Ausgewählter Ordner" können Sie zwischen "Interner Speicher" und
"SD-Karte" wählen, wenn Sie eine SD-Karte haben. Andernfalls können Sie nur den internen Speicher
verwenden.

<p align="center">
<img src="doc/images/android/download-dir-de.jpg" width="300">
</p>

Auf der SD-Karte werden die Karten im Ordner
`Android/data/com.peterlaurence.trekme/files/maps` gespeichert.

Sobald der Ordner geändert wurde, verwendet Ihr nächster Karten-Download diesen Ordner. Vorhandene
Karten werden jedoch nicht verschoben.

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
<img src="doc/images/android/rotation-oriented-de.jpg" width="300">
</p>

*Frei*

In diesem Modus können Sie die Karte beliebig drehen. Der Kompass wird immer angezeigt, und durch
Antippen wird die Karte nach Norden ausgerichtet. Sie können die Orientierung auch ein- oder
ausblenden, ohne dass sich das auf die Ausrichtung der Karte auswirkt.

## Ihre Karten speichern

Ab Android 10 werden alle Karten (ob im internen Speicher oder auf einer SD-Karte) gelöscht, wenn
TrekMe deinstalliert wird. Es wird daher dringend empfohlen, die integrierte Sicherungsfunktion von
TrekMe zu verwenden. So können Sie Ihre Karten zum Beispiel bei einem Telefonwechsel
wiederherstellen.

Um ein Archiv zu erstellen, drücken Sie in der Kartenliste lange auf die Karte (oder verwenden Sie
das Menü oben rechts > "Karten-Optionen anzeigen" und dann die drei Punkte der Karte) und wählen Sie
dann "Bearbeiten".

Drücken Sie in den Karteneinstellungen im Abschnitt "Karte" auf die Schaltfläche "Speichern".
Eine Meldung erklärt Ihnen dann, dass Sie den Ordner auf Ihrem Telefon auswählen müssen, in dem das
Archiv erstellt wird. Sie können einen beliebigen Ordner wählen oder einen neuen erstellen und ihn
zum Beispiel "TrekMe_Sicherungen" nennen.
Wenn Sie fortfahren, wird das Archiv erstellt, und Sie können den Fortschritt im
Benachrichtigungsbereich des Telefons verfolgen. Bleiben Sie während der Sicherung in TrekMe: Wenn
Sie die App verlassen, kann die Sicherung bis zu Ihrer Rückkehr angehalten werden.

Ein Archiv enthält alles, was zur Karte gehört (Kalibrierung, Markierungen, Orientierungspunkte usw.),
außer den Strecken. Um Ihre Strecken zu behalten, teilen Sie sie vom Tab "Strecken" aus im
GPX-Format.

Nach der Archivierung kann eine Karte mit der Funktion [Archiv importieren](#ein-archiv-importieren)
wiederhergestellt werden.

## <a id="map-sharing"></a>Kartenfreigabe

Eine Karte ist manchmal groß und braucht lange zum Herunterladen. Wenn jemand aus Ihrem
Freundeskreis ebenfalls TrekMe hat, können Sie dieser Person direkt eine Ihrer Karten senden. Das
funktioniert über WLAN, auch ohne Router oder Hotspot in der Nähe: Die beiden Geräte kommunizieren
direkt miteinander, daher muss auch das andere Gerät sein WLAN aktivieren. Achten Sie darauf, dass
WLAN aktiviert bleibt, und halten Sie die beiden Geräte relativ nah beieinander (auch wenn einige
Übertragungen mit mehreren Metern Abstand gelungen sind, zeigt die Erfahrung: Je näher die Geräte,
desto geringer das Fehlerrisiko).
Wichtig: Der Standort muss während des Vorgangs auf beiden Geräten aktiviert sein.

Öffnen Sie im Tab "Karten" das Menü oben rechts in der Kartenliste und dann "Empfangen oder senden".
Dort gibt es eine Schaltfläche zum Empfangen einer
Karte und eine zum Senden. Wenn Sie Empfangen wählen, zeigt der Bildschirm an, dass er auf eine Karte
wartet. Die beiden Geräte versuchen dann, eine Verbindung herzustellen. Dieser Schritt kann mehrere
Minuten dauern, haben Sie also Geduld.
In der Zwischenzeit tippt die andere Person auf die Schaltfläche zum Senden und wählt dann die zu
sendende Karte aus.

Sobald die Verbindung hergestellt ist, beginnt die Übertragung, und Sie können den Fortschritt in
Echtzeit verfolgen. Wenn alles gut geht, wird die Übertragung abgeschlossen und ein wunderschönes
Emoticon zeigt es Ihnen an. Andernfalls, insbesondere wenn die Übertragung unterbrochen wurde, kann
ein neuer Versuch gelingen (WLAN ist nicht 100 % zuverlässig).

Wenn die beiden Geräte wirklich zu lange brauchen, um sich zu verbinden und die Übertragung zu
starten (mehr als 5 Minuten), versuchen Sie, das Empfangen und das Senden zu stoppen und neu zu
starten. Als letzten Ausweg starten Sie beide Geräte neu und versuchen es erneut.
