***

**QUE ES MULTICAST**?

Para la transmisión de mensajes a través de una red de comunicaciones, existen dos principales:

```
1) punto a punto (equipo a equipo)
2) Broadcast , donde se envían desde un equipo a todos los hosts
```

El termino **MULTICAST** permite la transmisión de mensajes a un grupo determinado de hosts dentro de una red ( pero no a todos!)

IP soporta el servicio multicast utilizando las direcciones IP de clase D, las cuales se encuentran en el rango de 224.0.0.0 a 239.255.255.255.

La pertenencia a un grupo multicas IP es un proceso DINAMICO. Un equipo puede : 
```
1) Unirse grupos en cualquier momento
2) Abandonar grupos en cualquier momento
3) Ser miembro de x cantidad de grupos de multidifusion
4) Enviar datagramas hacia un grupo multicast sin ser un miembro
```

Cada grupo de multidifusion tiene una dirección única. Algunas son asignadas por el ISP y corresponden a grupos que siempre existen aun cuando actualmente no tenga members. (**DIRECCIONES BIEN CONOCIDAS**)

Existen otras **direcciones de multidifusion** que se crean cuando son necesarios y desechan cuando sus miembros llegan a 0


**EJEMPLOS DE DIRECCIONES BIEN CONOCIDAS**

```
1) 224.0.0.1 identifica agrupó de todos los hosts. Si 
se hace ping a este grupo, todos los hosts habilitados
para multicast en la red deben responder

2) 224.0.0.2 identifica al grupo de todos los enredadores
de una red
```

Existen **grupos temporales** que se definen para una aplicación particular y deben ser definidos antes de utilizarlos.

***

**NIVELES MULTICAST**

Existen unos niveles definidos para determinar el alcance del multicast. Estos niveles son : 

```
0 No se soporta multicast
1 Se soporta el envío de mensajes multicast, pero no su recepcion
2 Soporte total para multicast IP
```

Cuando un proceso envia un paquete a un grupo multicast, este es enviado a todos los miembros del grupo, pero no se garantiza la entrega del mensaje a los destinatarios.


***

**CLASE MULTICASTSOCKET**

Un MulticastSocket equivale a un DatagramSocket (UDP) con capacidades adicionales para unirse a los "grupos" de otros equipos multicast en internet

**CONSTRUCTORES**

**I MulticastSocket() throws IOException**

Crea un socket multicast, pero utiliza un puerto aleatorio para su funcionamiento

**II MulticastSocket(int puerto) throw IOException**

Crea un socket multicast y lo asocia a un puerto especifico


**METODOS DE INSTANCIA**

**I public void joinGroup(InetAddress dirMulticast) throws SocketException**

Permite que un equipo se una a un grupo multicast. Este método permite definir la dirección IP del grupo al cual se va a unir el equipo.

Para unirse a un grupo, es necesario crear primero un MulticastSocket con el puerto deseado ( si no se define un puerto, el socket se enlaza a un puerto anónimo) y luego utilizar el método joinGroup(InetAddress groupaddr)

La dirección IP que se utiliza como param corresponde a una clase D , en el caso de IPv4, direcciones que se encuentran en el rango entre 224.0.0.1 & 239.255.255.254

**EJEMPLO**

Equipo a unir con dirección IP 128.10.2.14 & dirección de grupo al que se desea unir 239.1.2.3
```
Dirección Unicast : 128.10.2.14
Dirección Multicast : 239.1.2.3

"Escuchara paquetes que llegan hacia esa dir"
```


**II public synchronized void send(DatagramPacket paquete, byte ttl) throws SocketException, IOException**

Se utiliza para enviar datos a los miembros del grupo correspondiente al MulticastSocket sobre el que se invoca. El segundo es el "TIME TO LIVE" que debe permanecer el paquete en la red, a la espera de encontrar un receptor valido. Luego de ese tiempo, se descarta el paquete

**III public void leaveGroup(InetAddress direccionMulticast) throws SocketException**

Para abandonar el grupo multicast. 


**IV public void setInterface(InetAddress dirección) throw SocketException**

Permite definir la dir IP de la tarjeta de red que se desea utilizar para las comunicaciones multicast, en el caso de los equipos multihomed

**V public InetAddress getInterface() throws SocketException**

Permite obtener la dirección IP a la que se encuentra ligado el MulticastSocket

***


