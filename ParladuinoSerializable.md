Esta clase representa un objeto que puede ser serializado o deserializado en formato JSON.

Debe ser heredada ya que contiene métodos virtuales que serán definidos por las clases derivadas.

Posee un en su definición la clausula `template <byte propCount>`, lo que indica que las clases derivadas deberán consignar el parámetro _propCount_.

El parámetro _propCount_ indica la cantidad de propiedades serializables que posee la clase derivada.

De esta clase derivan directamente:
*   _ParladuinoMessage_
*   _ParladuinoGenericPin_

Indirectamente:
*  _ParladuinoAnalogPin_
*   _ParladuinoDigitalPin_



