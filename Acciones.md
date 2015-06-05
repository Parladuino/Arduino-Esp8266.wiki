Los mensajes que se envían entre dispositivos poseen una propiedad llamada _Action_.
Esta propiedad indica qué operación debe ejecutar el destinatario del mensaje cuando recibe el mensaje.
La acciones posibles son:

*  NONE: no ejecuta ninguna tarea.
*  REPLY_TO_ID: consulta el estado de un dispositivo.
*  REPLY_TO_GROUP: consulta el estado de un grupo de dispositivos.
*  WRITE_TO_ID_AND_REPLY_TO_ID:  asigna valores en los pines de un dispositivo y ordena respuesta del estado del mismo al remitente.
*  WRITE_TO_ID_AND_REPLY_TO_GROUP: asigna valores en los pines de un dispositivo y ordena la respuesta del estado al grupo del remitente.
*  WRITE_TO_GROUP_AND_REPLY_TO_ID: asigna valores en los pines de un grupo de dispositivos y ordena respuesta del estado del mismo al remitente.
*  WITE_TO_GROUP_AND_REPLY_TO_GROUP: asigna valores en los pines de un grupo de dispositivos y ordena la respuesta del estado al grupo del remitente.
*  WRITE_TO_ID: asigna valores en los pines de un dispositivo.
*  WRITE_TO_GROUP: asigna valores en los pines de un grupo de dispositivos.
*  RESPOND_TO_ID: responde al destinatario.
*  RESPOND_TO_GROUP: responde al grupo.