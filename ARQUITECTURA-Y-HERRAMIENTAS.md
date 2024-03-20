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
<img src="https://miro.medium.com/v2/resize:fit:1400/1*tkAiRWvYmAi_RuRhRYgeiQ.jpeg" height="50px"/>
Se emplea la API proporcionada por los servicios de Google Cloud para procesar imágenes mediante Inteligencia Artificial. Esta API nos posibilita obtener las coordenadas geográficas de una foto específica, lo que nos permite determinar si el usuario ha visitado el lugar y ha tomado la fotografía en el monumento solicitado.



