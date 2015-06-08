# Clase Parladuino 

### Funciones

***

**Publicas**

`bool joinAP()`

 Retorna _true_ si puede unir al wifi especificado con la propiedad _SSID.


`bool startClient()`

`bool doHandShake()`

`bool send(ParladuinoMessage &arduino)`

`bool send(char (&data)[PARLADUINO_SERIALIZE_STRING_LENGTH])`

`char* buildMessage (ParladuinoMessage &message)`

`bool sendPing()`

***

**Privadas**

`char readOver(unsigned int timeSpam)`

`bool findOver(const __FlashStringHelper* target,unsigned int timeSpam)`
