# Clase ParladuinoMessage

### Propiedades

***

**Publicas**

`char fromID[9]` 
 
 ID del remitente.

`char fromGroup[9]` 

Grupo del remitente.

`char toID[9]`

ID del destinatario.

`char toGroup[9]`

Grupo del destinatario.

`uint8_t action`

Accion. Indica que se debe hacer con el mensaje.

`ParladuinoAnalogPin analogs[PARLADUINO_ANALOGS_COUNT]`

Lista de pines análogos.

`ParladuinoDigitalPin digitals[PARLADUINO_DIGITALS_COUNT]`

Lista de pines digitales.

`bool empty`

Indica si el mensaje esta vacío.
	

***

**Privadas**

`int _analogIndex`

propiedad de uso interno que indica la cantidad de pines análogos que contiene la colección _analogs[]_.

`int _digitalIndex`

propiedad de uso interno que indica la cantidad de pines digitales que contiene la colección _digitals[]_.