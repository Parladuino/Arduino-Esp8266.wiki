* `#define PARLADUINO_IP "AT+CIPSTART=\"TCP\",\"www.Mind-Tech.com.ar\",80"`

 dirección del servicio Parladuino.

* `#define PARLADUINO_ANALOGS_COUNT 3`

  cantidad máxima pines analógicos del mensaje

* `#define PARLADUINO_DIGITALS_COUNT 3`

  cantidad máxima pines digitales del mensaje

* `#define PARLADUINO_SERIALIZE_STRING_LENGTH 256 `

 tamaño en bytes del buffer para serialización.

* `#define PARLADUINO_DESERIALIZE_BUFFER_LENGTH 10 `
  
 tamaño máximo en bytes del valor de propiedad.  

* `#define PARLADUINO_MAX_PROPERTY_NAME_LENGTH 40`

 tamaño máximo en bytes del nombre de propiedad.  

* `#define PARLADUINO_PING_LAPSE 14000 `

 cantidad de milisengundos entre ping y ping

* `#define DEBUGING`

 debug por puerto serial (quitar para evitar el debug).


* `const prog_char PROGMEM PARLADUINO_QUOTATION  = '\"'`

 `const prog_char PROGMEM PARLADUINO_COLON  = ':'`

 `const prog_char PROGMEM PARLADUINO_OPEN_CURLY  = '{'`

 `const prog_char PROGMEM PARLADUINO_CLOSE_CURLY  = '}'`

 `const prog_char PROGMEM PARLADUINO_OPEN_BRACKET = '['`

 `const prog_char PROGMEM PARLADUINO_CLOSE_BRACKET = ']'`

 `const prog_char PROGMEM PARLADUINO_COMMA = ','`

 constantes utilies para serializacion y deserealizacion JSON