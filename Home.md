# Bienvenidos al wiki de Arduino-Esp8266 !

![Parladuino](https://avatars1.githubusercontent.com/u/12731315?v=3&s=460)

Esta librería nos permite conectar un Arduino, usando Esp8266 como placa WiFi, con otros dispositivos a través del servicio que brinda [Parladuino](http://www.mind-tech.com.ar/Parladuino).

Parladuino se encuentra en estado Beta, por lo tanto se ha desarrollado esta librería con algunas restricciones.
Esperamos en un futuro no muy lejano ir ampliando las posibilidades que este servicio ofrece.

### Consideraciones:

* Debe ser compilada con el IDE de Arduino version 1.0.6. (No compila con versiones posteriores).

* Debe incluirse en la compilación las siguientes librerías: [Base64](https://github.com/adamvr/arduino-base64),[Sha1](https://github.com/Cathedrow/Cryptosuite/tree/master/Sha)

* La placa Esp8266 debe tener el flasheado el v0.9.5.2 AT Firmware.

* La placa Esp8266 debe estar configurada para transmitir a 9600 baudios (AT+UART=9600,8,1,0,3).

* Se deshabilita la posibilidad de usar múltiples conexiones (AT+CIPMUX=0).

* Solo funciona con puertos seriales por software (se ha probado con éxito a 9600 baudios).

* Deberá modificarse la librería SoftwareSerial.h de la siguiente forma:`#define _SS_MAX_RX_BUFF 64 // RX buffer size` por `#define _SS_MAX_RX_BUFF 256 // RX buffer size`
  


