# Clase ParladuinoSerializable

### Metodos

***

**Publicos**

* `ParladuinoSerializable():_buffer(),_property (0),_itsIn(false) `

 Constructor de clase. Crea una instancia vacía de esta clase.

* `void serializeProperty( byte prop,int value,char (&result)[PARLADUINO_SERIALIZE_STRING_LENGTH])`

 Sobrecarga. Transforma una propiedad del tipo _int_ a formato JSON.

 Parametros:

 _prop_: numero de propiedad que se esta serializando.

 _value_: valor de la propiedad que se esta serializando.

 _result_: pasa por referencia. Contiene las propiedades en formato JSON.

* `void serializeProperty( byte prop,char* value,char (&result)[PARLADUINO_SERIALIZE_STRING_LENGTH])`

 Sobrecarga. Transforma una propiedad del tipo _char*_ a formato JSON.

 Parametros:

 _prop_: numero de propiedad que se esta serializando.

 _value_: valor de la propiedad que se esta serializando.

 _result_: pasa por referencia. Contiene el resultado de la serialización en formato JSON.

* `template <class T>
	void serializeArrayProperty(byte prop,T* value,int index,char (&result)[PARLADUINO_SERIALIZE_STRING_LENGTH])`

 Serializa una propiedad del tipo _array_ de objetos.

 Parámetros:

 _prop_: número de propiedad que se esta serializando.

 _T_:  valor del tipo _array_ que se esta serializando. 

 _index_: cantidad de elementos del array que se esta serializando.

 _result_: pasa por referencia. Contiene el resultado de la serialización en formato JSON.



* `void deserializeObject(char &c)	`

 actualiza el valor de un objeto con la cadena de _char_ recibida en formato JSON.

 Parámetros:

 _c_: siguiente caracter recibido en la cola del buffer del puerto serie donde se encuentra la placa wifi.


* `virtual void serialize(char (&result)[PARLADUINO_SERIALIZE_STRING_LENGTH]) = 0;`

 declaración de método para ser implementado por la clase derivada.  Debería llamar al método subyacente  _serializeProperty_ o _serializeArrayProperty_ según corresponda.


* `virtual void deserialize(char &c) = 0`

 declaración de método para ser implementado por la clase derivada.  Debería llamar al método subyacente  _deserializeObject_ según corresponda.

***

**Privados**

* `virtual void setProperty() = 0`

 declaración de método para ser implementado por la clase derivada. Debería asignar valores a la propiedades segun corresponda.


* `void writePropertyName(byte index,char (&result)[PARLADUINO_SERIALIZE_STRING_LENGTH])`

  Escribe el nombre de una propiedad en la serialización.