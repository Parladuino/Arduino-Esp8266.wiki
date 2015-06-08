# Clase Parladuino 

### Metodos

***

**Publicos**

* `Parladuino(Stream& serial):_lastPing (millis())`

 Constructor de clase.

* `void initialize(char* ssid,char* pass,char* user,char* password,char* group,char* id)`

 _Sobrecarga_.Inicializa una instancia de la clase e intenta establecer una conexión con el servidor de Parladuino, usando los siguientes parámetros.

 _parámetros:_

 _ssid_: corresponde a la propiedad _SSID

 _pass_:corresponde a la propiedad _PASS

 _user_: corresponde a la propiedad _USER

 _password_: corresponde a la propiedad _PASSWORD

 _group_: corresponde a la propiedad _GROUP

 _id_: corresponde a la propiedad _ID
       

* `void initialize()`

 _Sobrecarga_.Intenta establecer una conexión con el servidor de Parladuino.

* `void listen(ParladuinoMessage &message)`

 Lee el buffer del puerto serial a la espera de algún mensaje.

 _parámetros:_

 _message_: un objeto del tipo _ParladuinoMessage _ que sera actualizado con los datos recibidos por el puerto serial.


* `void apply(ParladuinoMessage &message)`

 Ejecuta la orden que venga en el mensaje según la propiedad _action_.

 _parámetros:_

 _message_: mensaje con los valores que se aplicaran al arduino.


* `void reply(ParladuinoMessage &message)`

 Envía un mensaje de retorno al remitente según indique la propiedad _action_.

 _parámetros:_

 _message_: mensaje que se devolverá.

* `void cleanBuffer()`

 Limpia el buffer del puerto serial donde esta conectado el Esp8266.

***

**Privados**