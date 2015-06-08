# Clase ParladuinoMessage 

### Metodos

***

**Publicos**

* `ParladuinoMessage()`

  _Sobrecarga_.Constructor de clase. Crea una instancia vacía de esta clase.

* `ParladuinoMessage(char* pToID,char* pToGroup)`

 _Sobrecarga_.Constructor de clase. Crea una instancia de esta clase con ID y Grupo de destinatario.

 _Parametros_:

 pToID: ID del destinatario del mensaje.

 pToGroup: Grupo del destinatario del mensaje.

* `void setFromID(char* value)`

 Asigna valor al ID del remitente del mensaje.

* `void setFromGroup(char* value)`

 Asigna valor al grupo del remitente del mensaje.

* `void setToID(char* value)`

 Asigna valor al ID del destinatario del mensaje.

* `void setToGroup(char* value)`

 Asigna valor al grupo del destinatario del mensaje.

* `void setAction(char* value)`

 Asigna valor a la acción del mensaje.

* `void serialize(char (&result)[PARLADUINO_SERIALIZE_STRING_LENGTH])`

 Implementa el método _serialize_ de la clase _ParladuinoSerializable_.

 Pasa el mensaje a formato JSON.

 _Parametros_:

 result: Se pasa por referencia. Es un _array_ de _char_ que contendrá el resultado de la serialización.

* `void deserialize(char &c)`

 Implementa el método _deserialize_ de la clase _ParladuinoSerializable_.

 Transforma un mensaje entrante en formato JSON al tipo _ParladuinoMessage_.

 _Parametros_:

 c: Caracter proveniente de la cola del buffer del puerto serial donde se encuentra la placa wifi.


* `void setProperty()`

 Implementa el método _setProperty_ de la clase _ParladuinoSerializable_.

 Asigna valor a las propiedades del mensaje en la deserialización.

***

**Privados**

* `void init(char* pToID,char* pToGroup)`

 Inicializa la instancia del mensaje con un ID y un grupo de destinatario. 

 _Parámetros:_

 pToID: ID del destinatario del mensaje.

 pToGroup: Grupo del destinatario del mensaje.

