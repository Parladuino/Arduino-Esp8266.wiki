# Clase Parladuino 

### Propiedades

***

**Publicas**

`Stream* _esp8266`:

Puerto serial donde conecta el ESP8266.

***

**Privadas**

`char* _SSID`:

ID del access point WiFi.

`char* _PASS`

Password del access point WiFi.

`char* _USER`

Clave publica otorgada por Parladuino cuando se crea una cuenta.

`char* _PASSWORD;`

Clave privada otorgada por Parladuino cuando se crea una cuenta.

`char* _ID;`

Identificador único con el que se reconoce al dispositivo que se conecta.

`char* _GROUP;`

Nombre del grupo al cual pertenece el dispositivo que se conecta.

`unsigned long _lastPing;`

Tiempo transcurrido desde el ultimo ping que se hace para mantener la conexión activa.
