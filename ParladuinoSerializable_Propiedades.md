# Clase ParladuinoSerializable 

### Propiedades

***

**Privadas**

`byte _indexes[propCount]`

Contador de posición para la deserialización. Se genera un indice para cada propiedad que se va a deserializar. 

Parámetros:

_propCount_: cantidad de propiedades que se van a deserializar.

`char _buffer[PARLADUINO_DESERIALIZE_BUFFER_LENGTH]`

porción de memoria reservada para guardar los valores que se van obteniendo en la deserialización, el tamaño se calcula teniendo en cuenta el máximo largo posible para el valor de una propiedad.

`bool _itsIn`

variable de control para saber si lo que se esta deserializando es el valor de la propiedad.

`byte _property`

variable de control que indica el numero de propiedad que se encuentra deserializando.