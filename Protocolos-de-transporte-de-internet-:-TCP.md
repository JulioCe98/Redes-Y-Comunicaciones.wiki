***
**Introduccion a TCP**

TCP se diseño especificamente para proporcionar un flujo de bytes confiable de extremo a extremo a través de una interred no confiable. Una **interred** difiere de una sola red debido a que sus diversas partes podrían tener diferentes tipologías, anchos de banda, retardos, tamaños de paquetes y otros parámetros


Cada maquina que soporta TCP tiene una entidad de transporte TCP, ya sea un procedimiento de biblioteca, un proceso de usuario o sea parte del kernel. 

La capa IP no ofrece ninguna garantía de que los datagramas se entregaran de manera apropiada, ni tampoco una indicación sobre que tan rápido se pueden enviar los datagramas. Corresponde a TCP enviar los data gramas con la suficiente rapidez como para hacer uso de la capacidad sin provocar una congestión ( también debe terminar los temporizadores  y retransmitir los data gramas que no se entreguen)

También corresponde a TCP re ensamblar los mensajes en mensajes con la secuencia apropiada.


***
**Modelo del servicio TCP**

1) El servicio TCP se obtiene al hacer que tanto el servidor como el receptor creen puntos terminales llamados **Sockets**

2) Socket tiene una dirección IP del host y un numero de 16 bits que es local para ese host, llamado **puerto**

3) Todas las conexiones TCP son **full duplex** y de punto a punto. Full duplex significa que el tráfico puede ir en ambas direcciones al mismo tiempo. punto a punto significa que cada conexión tiene exactamente dos puntos terminales . TCP no soporta la multidifusion ni la difusión.

4) TCP es un flujo de bytes, no de mensajes.


Cuando una aplicación pasa datos a TCP, este decide entre enviarlos de inmediato o almacenarlos en un buffer. Sin embargo, algunas veces la aplicación en realidad necesita que los datos se envíen de inmediato

Para forzar la salida de los datos, TCP tiene la noción de una bandera PUSH que se transporta en los paquetes. 

Cuando una aplicación tiene datos de alta prioridad que se deben procesar de inmediato , la aplicación emisora puede colocar cierta información de control en el flujo de datos y entregarla a TCP junto con a bandera URGENT. Son los denominados **datos urgentes**

Cuando los datos urgentes se reciben en el destino, la app receptora se interrumpe para encontrar los datos urgentes recibidos. El fin de estos datos se marcan pero el inicio no


***
**Protocolo TCP**

La entidad TCP emisora y receptora intercambia datos en forma de segmentos. Un **Segmento TCP** consiste en un encabezado fijo de 20 bytes ( mas una parte opcional), seguido de 0 o mas bytes de datos. El SW de TCP decide que tan grandes deben ser los segmentos : 
```
1) Cada segmento incluido en el encabezado TCP, debe caber en la carga útil de 65515 bytes del IP. 

2) Cada enlace tiene una MTU ( Unidad Máxima de Transferencia). Cada segmento debe caber en la MTU en el emisor y el receptor de modo que se pueda enviar y recibir en un solo paquete sin fragmentar

```

***

**EL ENCABEZADO DEL SEGMENTO TCP**

```
1) Puerto origen y puerto destino : Puntos terminales locales de conexion

2) Numero Secuencia & numero confirmación 

3) Longitud de encabezado TCP : indica la
cantidad de palabras de 32 bits contenidas
en el encabezado

4) 4 bits que no se usan

5) 8 Banderas de 1 bit

6) URG se establece en 1 si esta en uso el
**apuntador urgente**

7) el bit ACK se establece en 1 para indicar
que el numero de confirmación de recepcion
es valido

8) el bit PSH indica datos que se deben transmitir
de inmediato

9) el bit RST se usa para establecer de manera
repentina una conexión que se ha confundido 
debido a una falla de host

10) el bit SYN se usa para establecer conexiones

11) el bit FIN se usa para liberar una conexión

12) Se proporciona una **suma de verificación** para
agregar confiabilidad

13) el campo opciones ofrece una forma de agregar las características adicionales no cubiertas
por el encabezado normal

14) la opción **estampa de tiempo** transmite una estampa de tiempo enviada por el emisor y repetida por el receptor

15) la opción **SACK** permite a un receptor indicar al emisor los rangos de números de secuencia que ha recibido
```

***

**ESTABLECIMIENTO DE UNA CONEXION TCP**

```
1) Uno de los lados espera en forma pasiva una conexión entrante mediante la ejecución de primitivas LISTEN & ACCEPT 

2) El otro lado ejecuta una primitiva CONNECT en la que especifica la dirección y el puerto con el que se desea conectar (envía un segmento TCP con el bit SYN encendido y el bit ACK apagado y espera una respuesta)

3) Si algún proceso esta escuchando en el puerto, ese proceso recibe el segmento TCP entrante y puede entonces aceptar o rechazar la conexión. Si ACEPTA devuelve un segmento de confirmación de recepción

```

Una vulnerabilidad de implementar el acuerdo de 3 vías es que el proceso de escucha debe recordar su numero de secuencia tan pronto como responde a su propio segmento SYN. Esto significa que un emisor malicioso puede ocupar los recursos en un hosts si envía un flujo continuo de segmentos SYN y nunca les da seguimiento para completar la conexión. (**ATAQUE DE INUNDACION SYN**)

Una manera de defendésérse es el uso de la técnica **SYN COOKIES**


***

**LIBERACION DE UNA CONEXION TCP**

Para liberar una conexión, cualquiera de las partes puede enviar un segmento TCP con el bit FIN establecido, lo que significa que no tiene mas datos por transmitir. Sin embargo, puede que de un lado se sigan enviando datos, lo cual conlleva a que la conexión finaliza cuando se "apagan" en ambos sentidos (**FULL DUPLEX**)

Para evitar el problema de los dos ejercitos, se usan temporizadores. Si no llega una respuesta a un FIN en un max de dos tiempos de vida del paquete, el emisor del FIN libera la conexión

***

**MODELADO DE ADMINISTRACION DE CONEXIONES TCP**

Maquina de estados finitos para administrar conexiones TCP: 

```
CLOSED : no hay connexion activa o pendiente

LISTEN : el servidor espera una llamada entrante

SYN RCVD : llego una solicitud de conexión, espera       del tipo ACK

SYN SENT : la aplicación empezó a abrir conexión

ESTABLISHED : connexion normal de transferencia

FIN WAIT 1 : la app notifica que ya termino

FIN WAIT 2 : el otro lado acorde liberar

TIME WAIT : espera a que todos los packages expiren

CLOSING : ambos lados intentaron cerrar al tiempo

CLOSE WAIT : el otro lado inicia una liberación

LAST ACK : espera a que todos los paquetes expiren


```

El proceso es el siguiente:

```
1) La maquina emite una solicitud CONNECT

2) La entidad TCP local crea un registro de conexión

3) Lo marca en el estado SYN SENT

4) envia un segmento SYN

5) TCP envia el ultimo ACK del acuerdo de 3 vias

6) cambia el estado a ESTABLISHED (permite transferencia de datos)

7) Si ya termino ejecuta CLOSE

8) la entidad local envía un segmento FIN y espera el ACK correspondiente 

9) Al llegar el ACK se hace una transición al estado FIN WAIT 2 y cierra un sentido de la conexión

10) Al cerrar el otro lado, llega un FIN para el cual se envía una confirmación de recepción

11) Ahora ambos lados están cerrados, pero el TCP espera un tiempo igual al doble de tiempo de vida max del paquete para garantizar que todos los paquetes hayan expirado ( por si se perdió la confirmación de recepción)

12) TCP borra el registro de la conexión

```

***

