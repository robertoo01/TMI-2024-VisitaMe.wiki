<img src="https://raw.githubusercontent.com/JSantosFdez/Visita-Me-Wiki-img/main/Logo%20-%20horizontal.png" height="100px"/>
<hr>

# Descripción :
Para el diseño de este proyecto se ha decidido llevar a cabo una Progressive Web App la cual permite su utilización a través del navegador del dispositivo. 
<br>
Esta decisión viene dada tras un estudio de las ventajas y desventajas de los diferentes tipos de desarrollo (aplicación móvil o web) viendo como mayor desventaja del desarrollo móvil la dificultad para migrar una aplicación Android a un entorno iOS y viceversa, necesitando para ello, un mayor coste temporal y material del cual no disponemos actualmente. <br>

<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/d/d5/Progressive_Web_Apps_Logo.svg/1200px-Progressive_Web_Apps_Logo.svg.png" height="50px" />

<br>

Como nuestro objetivo es que cualquiera pueda disfrutar del sistema independientemente del sistema operativo del que disponga, se ha decidido desarrollar una **Aplicación Web Progresiva** que permite el acceso a ella a través de cualquier navegador web pudiendo, por ello, ser disfrutada a través de Google Chrome (navegador nativo en Android) o Safari (navegador nativo en iOS).

<img src="https://github.com/JSantosFdez/Visita-Me-Wiki-img/blob/arquitectura/OIG1.jpeg" height="150px">

<br><br>

# Herramientas:
Para el desarrollo de esta aplicación, tras un análisis de las herramienta existentes para ofrecer ciertos servicios necesarios para su funcionamiento, se han decidido hacer uso de las herramientas que se muestran a continuación.

## [Google Cloud Vision API](https://cloud.google.com/vision?hl=es):

<br>

<img src="https://miro.medium.com/v2/resize:fit:1400/1*tkAiRWvYmAi_RuRhRYgeiQ.jpeg" height="70px"/>

<br>

Se emplea la API proporcionada por los servicios de Google Cloud para procesar imágenes mediante Inteligencia Artificial. Esta API nos posibilita obtener las coordenadas geográficas de una foto específica, lo que nos permite determinar si el usuario ha visitado el lugar y ha tomado la fotografía en el monumento solicitado.

<br><br>

## [Google Maps Platform](https://developers.google.com/maps/apis-by-platform?hl=es-419):

<br>

<img src="https://miro.medium.com/v2/resize:fit:975/0*iReGwQyEHhyn1jsD.png" height="70px"/>

<br>

Se hará uso de las diferentes APIs que ofrece la plataforma de Google Maps para diferentes funciones de la aplicación entre las cuales se encuentran:
- Obtener lugares de interés cercanos a un punto dado.
- Conseguir las coordenadas de un determinado lugar a través de su nombre o ID.
- Generación de rutas a través de una serie de puntos dados.

<br><br>

## [ionic Framework](https://ionicframework.com/):

<br>

<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/2/24/Ionic-logo-landscape.svg/1200px-Ionic-logo-landscape.svg.png" height="50px"/>

<br>

El motivo principal para elegir Ionic Framework radica en su capacidad para facilitar el desarrollo de una aplicación web progresiva (PWA) con un enfoque móvil, mientras se asegura su compatibilidad con una amplia gama de dispositivos y navegadores. Además, ofrece un conjunto de herramientas y componentes diseñados específicamente para la creación de interfaces de usuario optimizadas para dispositivos móviles. 

Además, Ionic Framework facilita la adaptación de la aplicación a diferentes tamaños de pantalla y resoluciones, lo que es crucial para asegurar una experiencia consistente en una variedad de dispositivos móviles y mejorar así la experiencia de usuario de las personas que estén disfrutando del sistema desarrollado. Esto es especialmente importante cuando se trata de una PWA, ya que queremos que los usuarios puedan acceder a la aplicación desde cualquier navegador, independientemente del dispositivo que estén utilizando.

En resumen, Ionic Framework se elige por su capacidad para simplificar el desarrollo de una PWA con un enfoque móvil, garantizando al mismo tiempo la compatibilidad con una amplia gama de dispositivos y navegadores, lo que permite que la aplicación sea accesible para cualquier usuario, independientemente del sistema operativo subyacente.

<br><br>

## [GitHub](https://github.com/):

<br>

<img src="https://foundations.projectpythia.org/_images/GitHub-logo.png" height="50px"/>

<br>

Se opta por utilizar GitHub como herramienta multiusos para mantener el proyecto que se está desarrollando.
Entre las diferentes utilidades que se le están dando a este entorno destacan las siguientes:
- **Control de versiones del código**: Se lleva a cabo un control de las distintas versiones del proyecto, lo que nos permite regresar a versiones anteriores en caso de necesidad, además de facilitar la comparación y el estudio del progreso del proyecto entre las diferentes versiones.
- **Colaboración**: Se fomenta un desarrollo colaborativo, ya que esta plataforma permite que los diferentes miembros del equipo trabajen de forma simultánea en el proyecto. 
- **Utilización de la WiKi como documentación**: Se está utilizando la Wiki como herramienta de documentación del proyecto y para proporcionar una guía de usuario que se pueda consultar para comprender las diversas funcionalidades del sistema.

<br><br>

## [MediaWiki](https://www.mediawiki.org/wiki/API:Main_page/es):

<br>

<img src="https://www.mediawiki.org/static/images/icons/mediawikiwiki.svg" height="20px"/>
<img src="https://www.mediawiki.org/static/images/mobile/copyright/mediawikiwiki-wordmark.svg" height="20px"/>

<br>

Se hará uso de la API de MediaWiki para implementar la funcionalidad adicional de mostrar información sobre los monumentos visitados, como se detalla en el apartado de [requisitos funcionales](https://github.com/robertoo01/TMI-2024-VisitaMe/wiki/REQUISITOS-FUNCIONALES). Esta API proporciona acceso a una gran cantidad de datos y contenido disponible en Wikipedia y otros proyectos de Wikimedia.

La integración de esta API permitirá que nuestra aplicación obtenga información detallada sobre los lugares de interés que el usuario visite. Esto significa que, cuando los usuarios se desplacen a puntos de interés, la aplicación podrá ofrecerles información relevante y contextual sobre esos lugares.

Por ejemplo, si un usuario visita un monumento histórico, la aplicación puede mostrar detalles sobre la historia del monumento, su arquitectura, eventos importantes relacionados con él y cualquier otra información relevante disponible en Wikipedia. Esto enriquece la experiencia del usuario al proporcionarle contenido informativo y educativo sobre los lugares que visita.

<br><br>

## [ffmpeg.wasm](https://ffmpegwasm.netlify.app/docs/overview):

<br>

<img src="https://raw.githubusercontent.com/ffmpegwasm/ffmpeg.wasm/main/apps/website/static/img/logo192.png" height="80px"/>

<br>

Esta API ofrece la posibilidad de la generación de un vídeo de fotografías. Esta permite la posibilidad de mostrar dicho video creado a partir de las fotos directamente en el navegador cuando se incluya en los diferentes proyectos de servicio web.
<br><br>
Se hará uso de ella para que, una vez el usuario haya finalizado todo el recorrido, pueda recibir un vídeo recopilatorio de las diferentes fotos que ha tomado. Estas fotos serán seleccionadas por el propio usuario.


<br><br>
# Arquitectura:

A continuación, se muestra un diagrama a alto nivel de la arquitectura de la aplicación con las diferentes funcionalidades que deberían tener cada uno de sus componentes. 

<br>

<img src="https://github.com/JSantosFdez/Visita-Me-Wiki-img/blob/arquitectura/Introduce%20la%20ubicaci%C3%B3n.png" height="300px"/>

<br>

Este esquema a alto nivel detalla el siguiente comportamiento:
1. El usuario **introduce la ubicación** a la aplicación, ya sea compartiendo su ubicación o indicándolo textualmente.
2. La aplicación **solicita lugares emblemáticos** que se encuentren cerca a la API de Google Maps.
3. La API de Maps **devuelve un listado con los lugares de interés** a la aplicación.
4. La aplicación **ofrece la lista de ubicaciones** al usuario.
5. El usuario **fotografía los lugares de interés** y esas fotos son mandadas a la aplicación.
6. La aplicación **manda las fotos del usuario** a la API de Google Vision.
7. La API de Google Vision **retorna un JSON** con la información geográfica detectada a partir de esa fotografía.
8. Tras verificar los lugares por parte de la aplicación **se envía a Maps** los lugares visitados.
9. La API de Maps **devuelve el recorrido realizado** por el usuario.
10. El usuario elige las fotos que quiere incluir en el vídeo recopilatorio.
11. La herramienta de ffmpeg.wasm **devuelve el vídeo** con las imágenes seleccionadas.