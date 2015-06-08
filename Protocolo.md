El servicio de mensajes de Parladuino esta montado sobre tecnología websocket. Lo que permite una comunicación full-duplex entre cliente y servidor. 
Sobre este canal de comunicación se ha montado un protocolo en formato JSON, simple, reducido y lo suficientemente ductil como para que cualquier dispositivo con muy pocos recursos pueda implementar.

El protocolo tiene el siguiente formato:


```javascript
{"fi":"xxxxxxxx",
 "fg":"xxxxxxxx",
 "ti":"xxxxxxxx",
 "tg":"xxxxxxxx",
 "ac":###,
 "an":[{"p":###,
        "n":"xxxx",
        "v":#####}
      ,{...}],
 "dg":[{"p":###,
        "n":"xxxx",
        "v":#####},
       {...}]
}
```

donde:

| Propiedad     | Descripción        | Tipo   | bytes     |
| :------------:|:------------------ | :-----:| :--------:|
| fi            | ID remitente       | char   | 8         |
| fg            | grupo remitente    | char   | 8         |
| ti            | ID destinatario    | char   | 8         |
| tg            | grupo destinatario | char   | 8         |
| ac            | acción             | uint8_t| 3         |
| an            | pines analógicos   | array  | ---       |
| dg            | pines digitales    | array  | ---       |


Pines analógicos y digitales:

| Propiedad     | Descripción        | Tipo   | bytes     |
| :------------:|:------------------ | :-----:| :--------:|
| p             | numero de pin      | uint8_t| 3         |
| n             | nombre referencia  | char   | 4         |
| v             | valor              | int    | 5         |


>La longitud en bytes representada en las tablas anteriores fue reducida para que un Arduino pueda implementarla sin problemas de memoria. 
>Del lado del servidor esta longitud puede ser mas grandes.

[![IMAGE ALT TEXT HERE](http://img.youtube.com/vi/YOUTUBE_VIDEO_ID_HERE/0.jpg)](http://www.youtube.com/watch?v=YOUTUBE_VIDEO_ID_HERE)



