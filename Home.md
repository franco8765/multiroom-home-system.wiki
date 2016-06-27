# Multi-room home system

The goal is to create a system like SONOS or similar using free software.

Unos de los problemas que se quiere resolver es utilizar los dispositivos móviles como fuente de cualquier streaming.
Actualmente Volumio es muy bueno usando un repositorio local de audio bien sea en un NAS u otro.
El problema viene cuando se quiere usar un sistema de streaming  como spotify desde un smartphone.
Volumio implementa la función Spotify Connect que requiere premium para controlarlo. También  implementa AirPlay para iOS y funciona muy bien pero solo es útil para dispositivos Apple.

La idea es conseguir que cualquier dispositivo con bluetooth pueda conectarse al sistema y reproducir en cualquier habitación de forma sincronizada siendo el propio smartphone la fuente de audio.

Otro de los problemas es la conectividad bluetooth. Actualmente existen multitud de sistemas multiroom pero solo permiten una conexión por bluetooth.
Esto se va a intentar resolver creando un sistema distribuido de receptores bluetooth utilizando Raspberry pi que se colocarán en cada habitación y servirán tanto de receptor bluetooth como reproductor con Volumio.

Cuando un dispositivo se conecte a una Raspberry pi por bluetooth, esta creará un streming que será enviado a un controlador y este a su vez lo volverá a transmitir a los reproductores en cada habitación.

![](https://github.com/franco8765/multiroom-home-system/blob/master/Stream%20flow%20components.001.jpeg)

## Links
### Streaming

* https://volumio.org/forum/multi-room-audio-system-with-raspberry-icecast-and-volumio-t2569.html
* https://wiki.archlinux.org/index.php/Streaming_With_Icecast
* http://www.activasistemas.com/blog/2013/08/19/montate-tu-propio-servidor-de-musica-domestico-con-raspberry-pi-icecast2-y-mpd/
* http://darkice.org/
* http://icecast.org/ices/docs/ices-2.0.2/config.html
* https://bbs.archlinux.org/viewtopic.php?id=97598
* http://www.alsa-project.org/main/index.php/Asoundrc
* http://crysol.org/es/node/1063

### Volumio
* https://volumio.org/
* https://github.com/volumio/Volumio2/wiki/WebSockets-API-Reference