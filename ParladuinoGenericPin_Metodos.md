# Clase ParladuinoGenericPin

### Metodos

***

**Publicos**

* `ParladuinoGenericPin()`

 Sobrecarga.Constructor de clase. Crea una instancia vacía de esta clase.

* `ParladuinoGenericPin(unsigned int pValue,char* pName,int8_t pPin)`

 Sobrecarga.Constructor de clase. Crea una instancia de esta clase con valor, nombre de referencia y número de pin.

 Parametros:

 _pValue_: valor.

 _pName_: nombre de referencia.

 _pPin_: número.

* `void setName(char* value)`

 Asigna nombre de referencia del pin.

* `void setPin(char* value)`

 Asigna numero de pin.

* `void setValue(char* value)`

 Asigna valor al pin.

* `void serialize(char (&result)[PARLADUINO_SERIALIZE_STRING_LENGTH])`

 Implementa el método _serialize_ de la clase _ParladuinoSerializable_.

 Pasa el pin a formato JSON.

 Parametros:

 _result_: Se pasa por referencia. Es un _array_ de _char_ que contendrá el resultado de la serialización.

* `void deserialize(char &c)`

 Implementa el método _deserialize_ de la clase _ParladuinoSerializable_.

 Transforma un pin entrante en formato JSON al tipo _ParladuinoGenericPin_.

 Parametros:

 c: Caracter proveniente de la cola del buffer del puerto serial donde se encuentra la placa wifi.

* `void setProperty()`

 Implementa el método _setProperty_ de la clase _ParladuinoSerializable_.

 Asigna valor a las propiedades del pin en la deserialización.

***

**Privados**

* `void init(unsigned int pValue,char* pName,int8_t pPin)`

 Inicializa la instancia del pin con un valor, nombre de referencia y número de pin.

 Parámetros:

 _pValue_: valor.

 _pName_: nombre de referencia.

 _pPin_: número.
