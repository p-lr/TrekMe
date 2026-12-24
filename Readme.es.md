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
   * [Carpeta de descarga](#carpeta-de-descarga)
   * [Modo de rotación](#modo-de-rotación)
6. [Guardar sus mapas](#guardar-sus-mapas)
7. [Compartir mapa](#compartir-mapa)
8. [¿Qué debo hacer cuando...](doc/troubleshoot/troubleshoot.es.md)


## Visión general

TrekMe es una aplicación Android para ver su posición en un mapa topográfico, sin necesidad de
conexión a internet (salvo en casa, al crear el mapa). Puede descargar mapas del IGN (Francia,
Bélgica y España), USGS, Swiss Topo, Ordnance Survey y OpenStreetMap.

TrekMe está diseñada para consumir pocos recursos, con el fin de *maximizar la autonomía* durante una
excursión. La aplicación también es muy fluida en general.

La aplicación se organiza en cuatro pestañas, en la parte inferior de la pantalla: Mapas (sus
mapas), Rutas, Ajustes y Premium. Un mapa se abre a pantalla completa, sobre las pestañas: para
volver a donde lo abrió, use el botón de cerrar de la parte superior izquierda del mapa (o el gesto
de retroceso).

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

Un mapa se descarga desde una fuente de mapas (un proveedor). Google Maps es un ejemplo muy conocido,
pero sus mapas no son ideales para el senderismo.

Los institutos cartográficos nacionales ofrecen mapas mucho mejores para ello. Por ejemplo, IGN
España cubre España, USGS cubre los Estados Unidos e IGN Francia cubre toda Francia, incluidos sus
territorios de ultramar (Guadalupe, Martinica, Reunión, Tahití, etc.). Tenga en cuenta que no todos
los países tienen un servicio así. En el resto del mundo, OpenStreetMap tiene una cobertura mundial,
y OpenStreetMap HD ofrece una calidad mucho mejor.

Algunos proveedores requieren una suscripción: por ahora, solo IGN Francia (TrekMe Pro) y
OpenStreetMap HD (TrekMe Plus o Pro). Con los demás proveedores, la descarga es gratuita hasta un
determinado tamaño de mapa.

En la pestaña Mapas, pulse el botón "+" en la parte inferior derecha de la lista de mapas. La
creación de mapas se abre a pantalla completa: para salir, use el botón de cerrar de la parte
superior izquierda.

El mapa se abre en la última zona mostrada (la primera vez, se centra en su posición). Puede cambiar
de capa con el botón de la parte superior derecha:

<p align="center">
<img src="doc/images/android/map-creation-es.jpg" width="300">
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
<img src="doc/images/android/map-configuration-es.jpg" width="300">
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

Cuando todo esté listo, pulse el botón "Descargar". Se inicia un servicio de descarga y una
notificación se lo indica. Desde el área de notificaciones de su teléfono, puede:

* Ver el progreso de la descarga
* Cancelar la descarga

Cuando el servicio termina la descarga, recibe una notificación y hay un nuevo mapa disponible en la
lista de mapas.
Puede asignarle una imagen en miniatura, que aparecerá en la lista de mapas. Para ello, mantenga
pulsado el mapa en la lista de mapas y elija "Cambiar imagen en miniatura" en el menú que aparece.

#### Reanudar una descarga interrumpida

Cuando se interrumpe la descarga de un mapa (manualmente, o al apagarse el dispositivo, por
ejemplo), el mapa queda incompleto. La lista de mapas lo indica:

<p align="center">
<img src="doc/images/android/download-aborted-es.jpg" width="150">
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


## Características

### Medir una distancia

Hay dos formas de medir una distancia en TrekMe:

*En línea recta*

Mientras visualiza un mapa, es una opción del menú de la parte superior derecha: "Medir distancia".
Ajuste la medición desplazando los dos círculos azules.

<p align="center">
<img src="doc/images/android/distance-es.jpg" width="300">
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
<img src="doc/images/android/dist-on-track-es.jpg" width="300">
</p>

La distancia tiene en cuenta el desnivel *solo si* la ruta contiene datos de altitud para cada
punto.

### Mostrar la velocidad

Mientras visualiza un mapa, es una opción del menú de la parte superior derecha: "Mostrar velocidad".
La velocidad aparece al cabo de unos segundos.

<p align="center">
<img src="doc/images/android/speed-es.jpg" width="300">
</p>

### Añadir marcadores

Use el botón de añadir de la parte superior derecha (el marcador con un "+") y elija "Marcador".
Aparece un nuevo marcador en el centro de la pantalla, como este:

<p align="center">
<img src="doc/images/android/new-marker-es.jpg" width="300">
</p>

El círculo azul indica que el marcador se puede mover. Para moverlo, pulse dentro de la zona azul y
arrastre el marcador hasta donde quiera.
Cuando esté satisfecho con su posición, toque una vez el círculo azul. El marcador queda fijado en
su sitio.

Al tocar el marcador, aparece una ventana emergente como esta:

<p align="center">
<img src="doc/images/android/marker-popup-es.jpg" width="300">
</p>

Desde ahí, puede:

* Navegar hasta el marcador con Google Maps (icono de la parte superior derecha)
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
<img src="doc/images/android/landmark-1-es.jpg" width="300">
</p>

Por lo general, también se muestra la orientación al mismo tiempo. También puede añadir varios
puntos de referencia:

<p align="center">
<img src="doc/images/android/landmark-2-es.jpg" width="300">
</p>

### Bloquear la vista en la posición actual

A veces, quiere que la vista permanezca centrada en su posición (que el punto azul no salga nunca de
la pantalla). Para ello, bloquee la vista en su posición: en el menú de la parte superior derecha,
marque "Bloquear en posición". En este modo, cada vez que la aplicación recibe su posición (cada 4
segundos por defecto), la vista se desplaza y el punto azul permanece en el centro.

### Visualizar una grabación en tiempo real

Por defecto, cuando inicia una [grabación GPX](#grabación-gpx), la grabación en curso se muestra en
su mapa como una ruta naranja.
Esto solo funciona en los mapas que cubren la zona en la que se encuentra durante la grabación.

Aunque salga de TrekMe, al volver encontrará la ruta en tiempo real en su mapa, mientras la
grabación siga en curso.

<p align="center">
<img src="doc/images/android/live-route-es.jpg" width="300">
</p>

### Importar una ruta GPX

Hay dos formas de importar un archivo GPX: importar la ruta en un mapa (método 1), o en todos los
mapas que pueden mostrarla (método 2).

#### Método 1: importar en un mapa

Mientras visualiza un mapa, use el menú de la parte superior derecha y seleccione "Gestionar rutas".
Llega a la pantalla de gestión de rutas. Use el botón "Importar archivo GPX" de la parte inferior
derecha.

#### Método 2: importar en todos los mapas

En la pestaña Rutas, use el botón "+" de la parte inferior derecha de la
pantalla y luego "Importar archivos GPX".

Seleccione entonces el o los archivos GPX a importar. Las rutas se importan en todos los mapas que
pueden mostrarlas.

### Grabación GPX

Puede grabar su recorrido en formato GPX. Una vez detenida la grabación, la ruta aparece en la
pestaña Rutas y se añade automáticamente a los mapas que la cubren.

Una grabación GPX puede iniciarse desde cualquier mapa, con el botón de la parte inferior izquierda:

<p align="center">
<img src="doc/images/android/recording-button-es.jpg" width="300">
</p>

Toque el botón una vez para iniciar una grabación, y otra vez para detenerla. Durante la grabación,
aparece debajo un botón de pausa, y la distancia, los desniveles positivo y negativo y la duración se
muestran en la parte inferior de la pantalla.
Durante la grabación, se ejecuta un servicio dedicado, incluso si sale de TrekMe.
Si tiene Android 10 o superior, asegúrese de que:

- el permiso de ubicación de TrekMe esté configurado en "Permitir todo el tiempo", y no solo mientras se usa la aplicación.
- la optimización de la batería esté desactivada para TrekMe.

De lo contrario, es posible que algunos puntos no se registren y que aparezcan líneas rectas en la
ruta.

### Seguir una ruta

A veces, queremos usar el teléfono lo menos posible. Pero corremos el riesgo de equivocarnos de
camino y darnos cuenta bastante tarde, lo que puede alargar considerablemente la excursión.

Para evitarlo, el seguimiento de ruta le avisa cuando se aleja más de 50 m de una ruta (este umbral
se puede cambiar en los ajustes). Esta función solo está disponible con las ofertas premium.
El seguimiento de ruta se inicia desde un mapa, en el menú de la parte superior derecha >
"Seguir una ruta":

<p align="center">
<img src="doc/images/android/track-follow-es.jpg" width="300">
</p>

Luego, seleccione la ruta a seguir tocándola en el mapa. La ruta seleccionada adquiere entonces un
fino contorno negro.

<p align="center">
<img src="doc/images/android/track-follow-selected-es.jpg" width="300">
</p>

El seguimiento de ruta funciona mediante un servicio en segundo plano. Este servicio solo funciona
si se cumplen todas las condiciones siguientes:
- La optimización de la batería está desactivada para TrekMe
- El permiso de ubicación está configurado en "Permitir todo el tiempo"
- La ubicación está activada en el dispositivo


## Ajustes

Los ajustes de TrekMe están en la pestaña Ajustes.

### Iniciar en el último mapa

Por defecto, TrekMe se inicia en la lista de mapas. Pero también puede iniciarse en el último mapa
visto: configúrelo en la sección "General" > "Iniciar TrekMe en".


### Carpeta de descarga

Por defecto, TrekMe guarda todo en la memoria interna. Pero si tiene una tarjeta SD, **y** está
montada como **almacenamiento portátil**, puede usarla para guardar algunos de sus mapas.

**Atención**

Sea cual sea la versión de Android, todos los mapas guardados en la tarjeta SD se eliminan si se
desinstala TrekMe (Android lo impone).
Consulte la sección [Guardar sus mapas](#guardar-sus-mapas) para saber cómo evitarlo.

En la sección "Carpeta raíz" > "Carpeta seleccionada", puede elegir entre "Memoria interna" y
"Tarjeta SD" si tiene una tarjeta SD. De lo contrario, solo puede usar la memoria interna.

<p align="center">
<img src="doc/images/android/download-dir-es.jpg" width="300">
</p>

En la tarjeta SD, los mapas se guardan en la carpeta
`Android/data/com.peterlaurence.trekme/files/maps`.

Una vez cambiada la carpeta, su próxima descarga de mapa la utilizará. Pero los mapas existentes no
se mueven.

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
<img src="doc/images/android/rotation-oriented-es.jpg" width="300">
</p>

*Libre*

En este modo, puede girar el mapa libremente. La brújula se muestra siempre, y pulsarla alinea el
mapa al Norte. También puede mostrar u ocultar la orientación, sin ningún efecto sobre la alineación
del mapa.

## Guardar sus mapas

A partir de Android 10, todos los mapas (ya estén en la memoria interna o en una tarjeta SD) se
eliminan al desinstalar TrekMe. Por eso se recomienda encarecidamente usar la función de copia de
seguridad integrada en TrekMe. Le permitirá restaurar sus mapas si cambia de teléfono, por ejemplo.

Para crear un archivo de mapa, mantenga pulsado el mapa en la lista de mapas (o use el menú de la
parte superior derecha > "Mostrar opciones del mapa" y luego los tres puntos del mapa) y elija
"Editar".

En los ajustes del mapa, sección "Mapa", pulse el botón "Guardar".
Un mensaje le explica entonces que debe elegir la carpeta del teléfono en la que se creará el
archivo. Puede elegir la carpeta que quiera, o crear una nueva y llamarla, por ejemplo,
"TrekMe_copias".
Si continúa, se crea el archivo y puede seguir el progreso en el área de notificaciones del
teléfono. Permanezca en TrekMe durante la copia de seguridad: si sale de la aplicación, puede quedar
en pausa hasta que vuelva.

Un archivo de mapa contiene todo lo relacionado con el mapa (calibración, marcadores, puntos de
referencia, etc.), excepto las rutas. Para conservar sus rutas, compártalas en formato GPX desde
la pestaña Rutas.

Una vez archivado, un mapa puede restaurarse con la función de
[importación de archivos de mapa](#importar-un-archivo-de-mapa).

## <a id="map-sharing"></a>Compartir mapa

Un mapa a veces es pesado y tarda mucho en descargarse. Si alguien de su entorno también tiene
TrekMe, puede enviarle directamente uno de sus mapas. Funciona por Wifi, sin necesidad de un router
o punto de acceso cerca: los dos dispositivos se comunican directamente, así que el otro dispositivo
también debe activar su Wifi. Asegúrese de mantener el Wifi activado y de que los dos dispositivos
estén relativamente cerca (aunque algunas transferencias han funcionado con varios metros de
distancia, la experiencia muestra que cuanto más cerca estén, menor es el riesgo de error).
Importante: la ubicación debe estar activada en ambos dispositivos durante el procedimiento.

En la pestaña Mapas, abra el menú de la parte superior derecha de la lista de mapas y luego
"Recibir o enviar". Hay un botón para recibir un mapa y otro para enviarlo.
Cuando elige recibir, la pantalla indica que está esperando un mapa. Los dos dispositivos intentan
entonces establecer una conexión. Este paso puede durar varios minutos, así que tenga paciencia.
Mientras tanto, la otra persona usa el botón de enviar y elige el mapa a enviar.

Cuando se establece la conexión, comienza la transferencia y puede ver su progreso en tiempo real.
Si todo va bien, la transferencia llega hasta el final y un magnífico emoticono se lo indica. De lo
contrario, y en particular si la transferencia se ha interrumpido, un nuevo intento puede funcionar
(el Wifi no es 100 % fiable).

Si los dos dispositivos tardan realmente demasiado en conectarse y comenzar la transferencia (más de
5 min), intente detener y reiniciar la recepción y el envío. Como último recurso, reinicie los dos
dispositivos y vuelva a intentarlo.
