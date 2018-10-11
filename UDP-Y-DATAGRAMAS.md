***
**PROTOCOLO NO ORIENTADO A CONEXION (UDP)***

Existen aplicaciones que no usan el protocolo TCP dado que pueden beneficiarse de un modo de comunicación que envíe mensajes cuya llegada y orden de llegada no están garantizados. Este protocolo es el denominado UDP, el cual envía paquetes de datos a través de la red. Se introduce un nuevo concepto denominado **DATAGRAMA** el cual es un mensaje independiente y auto-contenido que se envía a través de la red

***
**UDP : USER DATAGRAM PROTOCOL (DEFINICION FORMAL)**
```
i. Proporciona comunicación NOAC
ii. Envía datagramas entre las aplicaciones
iii. Cada datagrama es independiente de los demás y no garantiza su llegada
iv. Se utiliza cuando el protocolo TCP no es necesario en el caso a utilizar
```

NOTA : 
```
1.En el protocolo UDP , cada paquete contiene el numero de puerto de su destino (0-65535) y UDP enluta el paquete hacia la aplicación apropiada

2.Se puede tener un servidor UDP y un servidor TCP escuchando por el mismo numero de puerto , sin que esto genere inconvenientes.
```


***
**DATAGRAMAS**

las aplicaciones que se comunican utilizando datagramas enviar y reciben paquetes de información independientes. El envío y entrega de los datagramas a su destino no esta garantizado como tampoco el orden de llegada.

Respecto a Java, podemos encontrar 3 clases que nos serán de mucha utilidad : 

```
1. DatagramSocket
2. DatagramPacket
3. MulticastSocket
```

***

**IGUALDADES & DIFERENCIAS ENTRE TCP Y UDP***

```
i. Al utilizar UDP no se cuenta con un canal confiable. Como no se utiliza
protocolos TCP, es necesario empaquetar bien la información usando la clase
DatagramPacket

ii Se conserva el concepto de Socket como puerta lógica por donde entra y sale
la info. Se utiliza la clase DatagramSocket
```

***

**CLASE DATAGRAMPACKET**

Permite empaquetar los mensajes para poder hablar de unidades de información auto-contenidas, es decir, unidades de información con todos los datos necesarios para que el mensaje pueda llegar a su destino final ( de allí se extrae y se devuelve una respuesta)

**CONSTRUCTORES**

** I.  DatagramPacket (byte buf[] , int long) **

Se usa solamente un buffer de bytes  y una longitud. Se utiliza para recibir datos a través de un DatagramSocket ( equivale a crear un buzo de entrada de datos)

** II  DatagramPacket  ( byte buf[], int longitud, InetAddress dir, int puerto)**

El segundo añade una especificación de la dirección y el puerto de destino , que es utilizada por un DatagramSocket para determinar a donde se enviaran los datos del paquete


**METODOS DE INSTANCIA **

** i  InetAddress getAddress()**

Devuelve la dirección IP del destino. Se utiliza para envios

** ii  int getPort()**

Devuelve el numero del puerto remoto hacia el cual va dirigido el DatagramPacket

** iii  byte[] getData()**

Devuelve un arreglo de bytes con los datos contenidos en el datagrama. Se utiliza para recuperar los datos del datagrama después de haberlo recibido

** iv int getLength()**

Devuelve la longitud de los datos validos contenidos en el arreglo de bytes, que se obtendrían con el método getData(). Habitualmente no coincide con la long del arreglo de bytes.


***

**LA CLASE DATAGRAMSOCKET**

Se utiliza tanto para enviar como para recibir DatagramPackets . Después de crearlo, se puede enviar y recibir. Se utiliza un único DatagramSocket para enviar paquetes a diferentes destinos y recibir paquetes de diferentes fuentes.


**CONSTRUCTORES**


**I DatagramSocket(int puerto) throws SocketException**

Crea un DatagramSocket con un numero de puerto elegido de forma aleatoria. Se utiliza del lado del cliente

**II DatagramSocket (int puerto) throws SocketException**

Crea un DatagramSocket que escucha en el numero de puerto especificado. Se utiliza del lado del servidor. Para enlazar un puerto libre aleatorio , puede especificarse un numero de puerto igual a 0






