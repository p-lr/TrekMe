<p align="center">
<img src="logo/app_name.png"/>
</p>

## <a id="summary"></a>Resumen

1. [Visión general](#visión-general)
2. [Resumen de características](#resumen-de-características)
3. [Mapas](#mapas)
   * [Descargar un mapa](#descargar-un-mapa)
   * [Importar un archivo de mapa](#importar-un-archivo-de-mapa)
4. [Características](#características)
   * [Medir una distancia](#medir-una-distancia)
   * [Mostrar la velocidad](#mostrar-la-velocidad)
   * [Añadir un marcador](#añadir-marcadores)
   * [Añadir un punto de referencia](#añadir-puntos-de-referencia)
   * [Bloquear la vista en la posición actual](#bloquear-la-vista-en-la-posición-actual)
   * [Visualizar una grabación en tiempo real](#visualizar-una-grabación-en-tiempo-real)
   * [Importar una ruta GPX](#importar-una-ruta-gpx)
   * [Grabación GPX](#grabación-gpx)
   * [Seguir una ruta](#seguir-una-ruta)
5. [Ajustes](#ajustes)
   * [Iniciar en el último mapa](#iniciar-en-el-último-mapa)
   * [Modo de rotación](#modo-de-rotación)
6. [Guardar sus mapas](#guardar-sus-mapas)
7. [Contacto](#contacto)


## Visión general

TrekMe es una aplicación para iPhone y iPad que le permite ver su posición en un mapa topográfico,
sin necesidad de conexión a internet (salvo en casa, al crear el mapa). Puede descargar mapas del IGN
(Francia, Bélgica y España), USGS, Swiss Topo, Ordnance Survey y OpenStreetMap.

TrekMe está diseñada para consumir pocos recursos, con el fin de *maximizar la autonomía* durante una
excursión. La aplicación también es muy fluida en general.

La aplicación se organiza en cuatro pestañas, en la parte inferior de la pantalla: Mapas (sus
mapas), Rutas, Ajustes y Premium. Un mapa se abre a pantalla completa, sobre las pestañas: para
volver a donde lo abrió, use el botón de cerrar de la parte superior izquierda del mapa.

La primera vez que TrekMe necesita su posición, iOS le pide permiso para acceder a ella. Elija
"Permitir al usar la app": es suficiente para todas las funciones, incluidas la
[grabación GPX](#grabación-gpx) y el [seguimiento de ruta](#seguir-una-ruta) con la pantalla
bloqueada. Si lo rechazó, puede cambiar de opinión en cualquier momento en la app Ajustes: abra los
ajustes de TrekMe y luego "Localización". Deje también activada la "Ubicación exacta": sin ella, su
posición es solo aproximada.

## Resumen de características

* Creación de mapas desde la aplicación:
    - IGN Francia (requiere TrekMe Pro)
    - Swiss Topo
    - EE. UU.: USGS
    - IGN España
    - IGN Bélgica
    - Reino Unido: Ordnance Survey
    - OpenStreetMap
* Marcadores (con comentarios y fotos opcionales)
* GPX: importación y grabación de rutas
* Indicador de orientación
* Indicador de velocidad
* Indicador de distancia en línea recta
* Bloquear la vista en la posición actual


Algunas características requieren una suscripción premium, disponible en la pestaña Premium:

* Cree tantas carpetas como quiera para organizar sus rutas
* Sin límite de tamaño de mapa
* Añada balizas para recibir una alerta al acercarse a lugares concretos del mapa
* … y más

## Mapas

### Descargar un mapa

Un mapa se descarga desde una fuente de mapas (un proveedor). La app Mapas es un ejemplo muy
conocido, pero sus mapas no son ideales para el senderismo.

Los institutos cartográficos nacionales ofrecen mapas mucho mejores para ello. Por ejemplo, IGN
España cubre España, USGS cubre los Estados Unidos e IGN Francia cubre toda Francia, incluidos sus
territorios de ultramar (Guadalupe, Martinica, Reunión, Tahití, etc.). Tenga en cuenta que no todos
los países tienen un servicio así. En el resto del mundo, OpenStreetMap tiene una cobertura mundial,
y OpenStreetMap HD ofrece una calidad mucho mejor.

Algunos proveedores requieren una suscripción: por ahora, solo IGN Francia (TrekMe Pro) y
OpenStreetMap HD (TrekMe Plus o Pro). Con los demás proveedores, la descarga es gratuita hasta un
determinado tamaño de mapa.

En la pestaña Mapas, pulse el botón "+" en la parte superior derecha de la lista de mapas. La
creación de mapas se abre a pantalla completa: para salir, use el botón de cerrar de la parte
superior izquierda.

El mapa se abre en la última zona mostrada (la primera vez, se centra en su posición). Puede cambiar
de capa con el botón de la parte superior derecha:

<p align="center">
<img src="doc/images/ios/map-creation-es.jpg" width="300">
</p>

La mayoría de los proveedores solo cubren una parte del mundo. Salvo OpenStreetMap, que cubre el
mundo entero, USGS por ejemplo solo cubre los Estados Unidos, IGN España solo cubre España, etc.

Puede entonces hacer zoom y desplazarse hasta la zona que le interesa.

Si hacer zoom manualmente no es la forma más fácil de encontrar su zona, hay otras tres opciones:

- Centrar el mapa en su posición, con el botón de ubicación de la parte superior de la pantalla.
- Buscar un lugar concreto, con el botón de búsqueda.
- Importar una ruta GPX. Para ello, abra el menú de la parte superior derecha (los tres puntos) y
seleccione "Importar archivo GPX". La ruta también se añadirá al mapa una vez descargado.
Para IGN Francia, desde este menú también puede superponer capas ("Capas superpuestas").

Cuando haya encontrado la zona adecuada, ajuste si es necesario la posición de los dos círculos
azules: delimitan la zona a descargar. Luego pulse "Validar" en la parte inferior de la pantalla.
Aparece entonces un menú desde el que se inicia la descarga:

<p align="center">
<img src="doc/images/ios/map-configuration-es.jpg" width="300">
</p>

Los proveedores de mapas ofrecen distintos niveles de zoom, desde 1 (el globo entero) hasta 18 (un
mapa muy detallado).
En la mayoría de los casos, no necesita los niveles 1 a 10, y el nivel 17 rara vez es necesario.
Salvo que sepa lo que hace, se recomienda mantener los ajustes por defecto, sobre todo el nivel
mínimo.

La cantidad de teselas a descargar depende directamente del tamaño de la zona y de los niveles de
zoom mínimo y máximo. Cuanto más bajo es el nivel mínimo y más alto el máximo, más hay que
descargar. Por tanto, lo más sencillo es ajustar la zona a descargar.
El tamaño estimado del mapa, en MB, lo refleja.
Tenga en cuenta que descargar cientos de MB puede llevar horas, así que se recomienda encarecidamente
seleccionar solo la zona que necesita.

Cuando todo esté listo, pulse el botón "Descargar". La descarga se inicia y puede seguir su progreso
en la parte superior de la lista de mapas, donde un botón también le permite cancelarla.

A diferencia de una grabación GPX, la descarga no continúa en segundo plano: mantenga TrekMe abierta,
con la pantalla encendida, hasta el final. Si cambia a otra app o se bloquea la pantalla, la descarga
se interrumpe poco después y el mapa queda incompleto (consulte
[Reanudar una descarga interrumpida](#reanudar-una-descarga-interrumpida)).

Cuando termina la descarga, un mensaje se lo indica y hay un nuevo mapa disponible en la lista de
mapas.
Puede asignarle una imagen en miniatura, que aparecerá en la lista de mapas. Para ello, mantenga
pulsado el mapa en la lista de mapas y elija "Cambiar imagen en miniatura" en el menú que aparece.

#### Reanudar una descarga interrumpida

Cuando se interrumpe la descarga de un mapa (manualmente, o porque salió de TrekMe durante la
descarga, por ejemplo), el mapa queda incompleto. La lista de mapas lo indica:

<p align="center">
<img src="doc/images/ios/download-aborted-es.jpg" width="150">
</p>

Durante las 24 horas siguientes al inicio de la descarga, TrekMe le propone reanudarla desde la
lista de mapas. Además, al abrir un mapa incompleto, TrekMe le propone repararlo (también puede
hacerlo desde los ajustes del mapa, con "Analizar y reparar"): solo se descargan entonces las partes
que faltan del mapa.
La reparación es gratuita durante los 30 días siguientes a la descarga del mapa. Después, requiere
TrekMe Plus o Pro.


### Importar un archivo de mapa

Un archivo de mapa es un fichero zip creado con la función de
[copia de seguridad](#guardar-sus-mapas), por usted o por otra persona. Para importarlo, vaya a la
pestaña Mapas y luego al menú de la parte superior derecha de la lista de mapas >
"Importar archivo de mapa".
Pulse entonces el botón "Seleccionar carpeta de archivos", en el centro de la pantalla. Navegue
hasta la carpeta que contiene el o los archivos y selecciónela. TrekMe muestra entonces los archivos
reconocidos, que puede importar uno por uno.
El archivo de mapa debe estar en una carpeta accesible desde la app Archivos: si alguien se lo ha
enviado (por correo electrónico, por ejemplo), guárdelo primero en la app Archivos.


## Características

### Medir una distancia

Hay dos formas de medir una distancia en TrekMe:

*En línea recta*

Mientras visualiza un mapa, es una opción del menú de la parte superior derecha: "Medir distancia".
Ajuste la medición desplazando los dos círculos azules.

<p align="center">
<img src="doc/images/ios/distance-es.jpg" width="300">
</p>

*A lo largo de una ruta*

Cuando sigue una ruta durante una excursión, a veces es útil conocer la distancia entre dos puntos
de la ruta. Por ejemplo, puede saber la distancia que le queda hasta un punto concreto y evaluar si
tiene tiempo suficiente para ir y volver.

Este modo se activa o desactiva desde las opciones de una ruta: toque la ruta y, en el menú (los
tres puntos) del panel que aparece, marque "Distancia en ruta".
Aparecen entonces dos círculos azules sobre la ruta. La parte de la ruta entre los dos círculos se
resalta en rojo y se indica su longitud:

<p align="center">
<img src="doc/images/ios/dist-on-track-es.jpg" width="300">
</p>

La distancia tiene en cuenta el desnivel *solo si* la ruta contiene datos de altitud para cada
punto.

### Mostrar la velocidad

Mientras visualiza un mapa, es una opción del menú de la parte superior derecha: "Mostrar velocidad".
La velocidad aparece al cabo de unos segundos.

<p align="center">
<img src="doc/images/ios/speed-es.jpg" width="300">
</p>

### Añadir marcadores

Use el botón "+" de la parte superior derecha y elija "Marcador".
Aparece un nuevo marcador en el centro de la pantalla, como este:

<p align="center">
<img src="doc/images/ios/new-marker-es.jpg" width="300">
</p>

El círculo azul indica que el marcador se puede mover. Para moverlo, pulse dentro de la zona azul y
arrastre el marcador hasta donde quiera.
Cuando esté satisfecho con su posición, toque una vez el círculo azul. El marcador queda fijado en
su sitio.

Al tocar el marcador, aparece una ventana emergente como esta:

<p align="center">
<img src="doc/images/ios/marker-popup-es.jpg" width="300">
</p>

Desde ahí, puede:

* Ver el itinerario hasta el marcador en la app Mapas (icono de la parte superior derecha)
* Editar el marcador (cambiar su nombre, añadir un comentario o una foto)
* Mover el marcador (vuelve a aparecer el círculo azul, que indica que se puede mover)
* Eliminar el marcador


### Añadir puntos de referencia

Un punto de referencia es un marcador especial. Se dibuja una línea morada entre su posición actual
y el punto de referencia, junto con la distancia que los separa. Así, puede fijarse un objetivo
lejano y ver siempre su dirección en la pantalla.
Para añadir un punto de referencia, use el mismo botón que para los marcadores y elija
"Punto de referencia".

<p align="center">
<img src="doc/images/ios/landmark-1-es.jpg" width="300">
</p>

Por lo general, también se muestra la orientación al mismo tiempo. También puede añadir varios
puntos de referencia:

<p align="center">
<img src="doc/images/ios/landmark-2-es.jpg" width="300">
</p>

### Bloquear la vista en la posición actual

A veces, quiere que la vista permanezca centrada en su posición (que el punto azul no salga nunca de
la pantalla). Para ello, bloquee la vista en su posición: en el menú de la parte superior derecha,
marque "Bloquear en posición". En este modo, cada vez que la aplicación recibe su posición (por
defecto, cada 5 m recorridos), la vista se desplaza y el punto azul permanece en el centro.

### Visualizar una grabación en tiempo real

Por defecto, cuando inicia una [grabación GPX](#grabación-gpx), la grabación en curso se muestra en
su mapa como una ruta naranja.
Esto solo funciona en los mapas que cubren la zona en la que se encuentra durante la grabación.

Aunque cambie a otra app o bloquee la pantalla, encontrará la ruta en tiempo real en su mapa,
mientras la grabación siga en curso.

<p align="center">
<img src="doc/images/ios/live-route-es.jpg" width="300">
</p>

### Importar una ruta GPX

Hay dos formas de importar un archivo GPX: importar la ruta en un mapa (método 1), o en todos los
mapas que pueden mostrarla (método 2).

#### Método 1: importar en un mapa

Mientras visualiza un mapa, use el menú de la parte superior derecha y seleccione "Gestionar rutas".
Llega a la pantalla de gestión de rutas. Use el botón "Importar archivo GPX" de la parte inferior
derecha.

#### Método 2: importar en todos los mapas

En la pestaña Rutas, use el botón "+" de la parte superior derecha de la
pantalla y luego "Importar archivos GPX".

Seleccione entonces el o los archivos GPX a importar. Las rutas se importan en todos los mapas que
pueden mostrarlas.

### Grabación GPX

Puede grabar su recorrido en formato GPX. Una vez detenida la grabación, la ruta aparece en la
pestaña Rutas y se añade automáticamente a los mapas que la cubren.

Una grabación GPX puede iniciarse desde cualquier mapa, con el botón de la parte inferior izquierda:

<p align="center">
<img src="doc/images/ios/recording-button-es.jpg" width="300">
</p>

Toque el botón una vez para iniciar una grabación, y otra vez para detenerla. Durante la grabación,
aparece debajo un botón de pausa, y la distancia, los desniveles positivo y negativo y la duración se
muestran en la parte inferior de la pantalla.
La grabación continúa aunque cambie a otra app o bloquee la pantalla: iOS lo indica con un indicador
azul en la parte superior de la pantalla. El permiso de ubicación "Cuando se use la app" es
suficiente para ello, ya que una grabación en curso cuenta como uso de la app.

En cambio, no fuerce el cierre de TrekMe durante una grabación (deslizando la app hacia arriba en el
selector de apps): eso interrumpe la grabación.

### Seguir una ruta

A veces, queremos usar el teléfono lo menos posible. Pero corremos el riesgo de equivocarnos de
camino y darnos cuenta bastante tarde, lo que puede alargar considerablemente la excursión.

Para evitarlo, el seguimiento de ruta le avisa cuando se aleja más de 50 m de una ruta (este umbral
se puede cambiar en los ajustes). Esta función solo está disponible con las ofertas premium.
El seguimiento de ruta se inicia desde un mapa, en el menú de la parte superior derecha >
"Seguir una ruta":

<p align="center">
<img src="doc/images/ios/track-follow-es.jpg" width="300">
</p>

Luego, seleccione la ruta a seguir tocándola en el mapa. La ruta seleccionada adquiere entonces un
fino contorno negro.

<p align="center">
<img src="doc/images/ios/track-follow-selected-es.jpg" width="300">
</p>

El seguimiento de ruta continúa aunque cambie a otra app o bloquee la pantalla, siempre que:
- TrekMe tenga permiso para acceder a su ubicación ("Cuando se use la app" es suficiente)
- La Localización esté activada en el dispositivo (Ajustes > Privacidad y seguridad > Localización)
- No fuerce el cierre de TrekMe

Cuando se aleja de la ruta, TrekMe emite un sonido, hace vibrar el dispositivo y muestra una
notificación. El sonido se reproduce incluso en modo silencio, al volumen multimedia (música,
vídeos): asegúrese de que no esté a cero. Si TrekMe no tiene permiso para enviar notificaciones,
oirá la alerta, pero el dispositivo no vibrará y la alerta no aparecerá en la pantalla bloqueada.
Puede permitirlas en la app Ajustes: abra los ajustes de TrekMe y luego "Notificaciones".


## Ajustes

Los ajustes de TrekMe están en la pestaña Ajustes.

### Iniciar en el último mapa

Por defecto, TrekMe se inicia en la lista de mapas. Pero también puede iniciarse en el último mapa
visto: configúrelo en la sección "General" > "Iniciar TrekMe en".


### Modo de rotación

Puede elegir entre tres modos de rotación:

* Ninguno (por defecto)
* Rotar solo al mostrar orientación
* Libre

*Rotar solo al mostrar orientación*

En este modo, el mapa gira según la orientación de su dispositivo *si* activa la visualización de la
orientación (mientras visualiza un mapa, menú de la parte superior derecha > Mostrar orientación).
Cuando la orientación está activada, aparece además en la parte inferior derecha una pequeña
brújula, cuya aguja roja indica el Norte. Puede desactivar temporalmente la rotación del mapa en
cualquier momento desactivando la visualización de la orientación. En ese caso, el mapa se alinea al
Norte y la brújula desaparece. Tenga en cuenta que en este modo, pulsar la brújula no tiene ningún
efecto.
Por ejemplo:

<p align="center">
<img src="doc/images/ios/rotation-oriented-es.jpg" width="300">
</p>

*Libre*

En este modo, puede girar el mapa libremente. La brújula se muestra siempre, y pulsarla alinea el
mapa al Norte. También puede mostrar u ocultar la orientación, sin ningún efecto sobre la alineación
del mapa.

## Guardar sus mapas

Todos los mapas se borran si elimina TrekMe de su dispositivo. Tampoco forman parte de las copias de
seguridad del dispositivo (iCloud u ordenador), porque ocupan mucho espacio: si restaura su
dispositivo o configura uno nuevo a partir de una copia de seguridad, no los recuperará. Por eso se
recomienda encarecidamente usar la función de copia de seguridad integrada en TrekMe. Le permitirá
restaurar sus mapas si cambia de teléfono, por ejemplo.

Para crear un archivo de mapa, mantenga pulsado el mapa en la lista de mapas (o use el menú de la
parte superior derecha > "Mostrar opciones del mapa" y luego los tres puntos del mapa) y elija
"Editar".

En los ajustes del mapa, sección "Mapa", pulse el botón "Guardar".
Un mensaje le explica entonces que debe elegir la carpeta en la que se creará el archivo. Puede
elegir la carpeta que quiera, o crear una nueva y llamarla, por ejemplo, "TrekMe_copias".
Si continúa, se crea el archivo y puede seguir el progreso en los ajustes del mapa. Permanezca en
TrekMe durante la copia de seguridad: si sale de la aplicación, puede quedar en pausa hasta que
vuelva.

Un archivo de mapa contiene todo lo relacionado con el mapa (calibración, marcadores, puntos de
referencia, etc.), excepto las rutas. Las rutas, en cambio, forman parte de las copias de seguridad
del dispositivo. También puede compartirlas en formato GPX desde la pestaña Rutas.

Una vez archivado, un mapa puede restaurarse con la función de
[importación de archivos de mapa](#importar-un-archivo-de-mapa).

## Contacto

Para cualquier pregunta, problema o sugerencia, escriba a [plr.devs@gmail.com](mailto:plr.devs@gmail.com).
