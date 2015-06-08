# Clase Parladuino 

### Funciones

***

**Publicas**

`bool joinAP()`

 Retorna _true_ si puede unirse al wifi especificado con la propiedad _SSID.

`bool startClient()`

Retorna _true_ si puede configurar el cliente de wifi.

`bool doHandShake()`

Retorna _true_  si puede negociar y establecer una conexión con el servidor de Parladuino.

`bool send(ParladuinoMessage &message)`

Retorna _true_  si puede serializar y enviar un mensaje del tipo _ParladuinoMessage _a través del servidor de Parladuino.

`bool send(char (&data)[PARLADUINO_SERIALIZE_STRING_LENGTH])`

Retorna _true_  si puede enviar un mensaje del tipo _char_ a través del servidor de Parladuino.

`bool sendPing()`

Retorna _true_  si puede enviar un ping al servidor de Parladuino para detectar si la conexión esta aun activa.

***

**Privadas**

`char readOver(unsigned int timeSpam)`

`bool findOver(const __FlashStringHelper* target,unsigned int timeSpam)`