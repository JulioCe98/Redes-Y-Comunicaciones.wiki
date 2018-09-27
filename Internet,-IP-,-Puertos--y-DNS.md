***
**#INTERNET**

Es la red basada en IP mas grande del mundo. Es un grupo amorfo de computadoras alrededor del mundo, que se comunican entre si usando IP Protocolos

Internet no es propiedad de nadie, pero hay piezas que si.

***
**#DIRECCIONES IP**

Son direcciones únicas asignadas a cada uno de los nodos de la red , a continuación se mencionaran algunas redes y sus posibles usos actualmente:
```
1. Redes que comienzan por 10, 172.16, 172.31 y 192.168 se encuentran sin asignar. Se utilizan para construcción de redes privadas que no se pueden ver en internet

2. las redes IPV4 que comienzan por 127 significan el retorno del bucle local ( APUNTAN A LA COMPUTADORA LOCAL)

3.  Las direcciones 0.0.0.0 siempre se refieren al HOST DE ORIGEN

4.  Las redes IPV4  que comienzan por 0, se refieren al host en la misma red LAN

5.  la IPV4 que usa el mismo numero para cada uno de los 4 bytes es de DIFUSION. Paquetes enviados a esta dirección, se reparten en todos los nodos de la red local
```

Para evitar que hayan conflictos con las direcciones IP de internet, las direcciones IPV4 se asignan a los proveedores de internet por su registro regional de internet.

Debido a la creciente escasez por la demanda de direcciones ip, muchas usan traducción de direcciones red NAT

IP es un protocolo **NOAC** (No orientado a conexión) responsable de proveer las funciones que permiten liberar un paquete desde una fuente a  un destino sobre un sistema interconectarlo. 

Una definición mas formal de NOAC, es que no garantiza : 
```
* Control de flujo
* Controles de secuencia
* Reconocimientos
* No establece una sesion 
```

IP no garantiza la entrega de datos. No se requiere enviar un aviso de que los datos fueron recibidos. Ni el emisor ni el receptor son notificados cuando se presenta algún problema. El reconocimiento de los packages es responsabilidad del protocolo de transporte del nivel superior.

***
**##CLASES DE DIRECCIONES IP**

Hasta hace algunos años, el manejo de direcciones IP estaba basado en **Esquemas de direccionamiento Classful**, el cual agrupaba direcciones en 5 clases diferentes, pero debido al agotamiento en las IP , se ha pasado al **Esquema de direccionamiento Classless, donde ya no se manejan tamaños fijos para las porciones de red y host en IP, se utiliza un **Prefijo de RED** que permite identificar cuantos de los its de la dirección corresponden a la id de la red.


1. **DIRECCIONES CLASSFULL**

Las direcciones se encuentran divididas en dos partes:
```
1) Una que define cuales bits se utilizan para identificar a la red

2) Una que define cuales bits se usan para identificar a cada equipo dentro de la red.
```

Para identificar cuales equipos se encuentran dentro de una misma red se utiliza la **Mascara de Red**. Este consiste en un nuevo IP en donde todos los bits que corresponden a la red se colocan en uno.

Existen 5 clases (A,B,C,D,E), las 2 ultimas son para situaciones especiales.


1.1  **Clase A(Prefijo/8)** 
```
Se utiliza para redes con numero grande de host. Permite definir un máximo de : 

==>Host (2^24-2) restando 0.0.0.0 y 1.1.1.1

==>Red (2^7-2) restando 0.0.0.0(ruta x defecto) y 127.0.0.0(loopback)
```
Description : 
```
I Bit es 0

II Siguientes VII Bits, identifican la red

III XXIV restantes identifican al host
```


1.2 **Clase B(Prefijo/16)** 
```
 Se usan en redes medianas, define  : 

==> Capacidad del bloque de direcciones 2^30 corresponde al 25% del espacio de direccionamiento de IPV4

==> Red 2^14
```
Description : 
```
I II primeros bits, 1 y 0

II RED XIV Siguientes 

III HOST XVI bits restantes 
```


1.3 **Clase C(Prefijo/24)** 

Utilizadas para redes LAN , ya que permite:
```
==> 2^8-2 EQUIPOS

==> 2^29 bloques de direcciones corresponde al 12,5% del total del espacio de direccionamiento IPV4

==> 2^21 REDES
```
Descripción
```
I III primeros bits , siempre son 1 1 y 0

II XXI bits siguientes identifican la RED

III VIII identifican el HOST
```

1.4 **Clase D** 
```
Uso de comunicaciones MULTICAST, enviar mensajes desde un HOST hacia un grupo de HOSTS dentro de la red
```
Descripción

```
==> IV primeros bits en 1110
```


1.5 **Clase E** 

 Uso netamente experimental. 
```
I Sus 4 primeros bits son 1111
```

2 **DIRECCIONES CLASSLESS** 

Elimina la idea de clases tradicionales y la noción del campo de subred en la dir IP.Solamente se habla de :
```
* Prefijo de red
* Campo de Host
* Mascara del prefijo
```

3 **DIRECCIONES LOOPBACK**

Las direcciones de loopback son aquellas que están reservadas para la comunicación de un host consigo mismo, por ejemplo la dirección 127.0.0.0 o la 127.0.0.1


***
**#PUERTOS**

Las computadoras que poseen IP tienen miles de puertos lógicos. Estos no son medios físicos. Cada uno de los puertos se identifica entre 1 y 65535. Cada puerto tiene un servicio en particular : 
```
* ==> Puerto 80 es para HTTP (Conexiones Entrantes)

* ==> Puerto entre 1 y 1023 están reservados para servicios "finger" (FTP, HTTP, IMAP)
```

***
**DNS**

DNS se introdujo cuando muchos se dieron cuenta que los seres humanos no eran muy buenos recordando direcciones IP. 

DNS es una base de datos distribuida que proporciona un sistema jerárquico de nombres para identificar a cada uno de los equipos de la red de internet.

Utiliza **Resolutores** (Resolvers), **servidores de nombres** (Name Servers) y **Espacio de nombres de dominios** (Domain Name Space)

Un resolver envia una solicitud a un servidor de nombres. Este devuelve la información solicitada, luego dirige la solicitud a otro servidor de nombres o devuelve error.

DNS es una estructura de tipo "árbol", denominada espacio de nombres del dominio. Cada **dominio** o nodo, tiene un nombre asignado y puede contener **subdominios**. El nombre del dominio identifica la posición dentro de la base de datos. Un "." separa cada segmento del nombre de cada nodo de red del dominio DNS.
```
Ejemplo : Icesi.edu especifica:

* Icesi como subdominio
* Edu como dominio padre
```
Debe contarse con un servidor DNS encargado del dominio de cada organización. Cada subdominio tiene un nombre único dentro de su dominio padre.

Los nombres DNS están formados por su ruta de ubicación en el árbol DNS, empezando desde el nombre del nodo hasta la raíz (FQDN)

El dominio **raiz** o **root** es administrado por la ICANN ( Nodo origen de la jerarquía DNS y grupo sin animo de lucro)

Los dominios con **Alto nivel o Hight level** agrupan las organizaciones dependiendo del tipo de servicios que ofrecen : 
```
* COM  
* NET
* ORG
* GOV
* EDU
* MIL
```
Nota : Las 3 primeras son administradas por **Network Solutions**

En este nivel también se encuentran dominios asignados a países  : 
```
* Co
* Us
* Ca
* Es
```
Nota: Con el paso del tiempo se pueden crear nuevos dominios....!
***