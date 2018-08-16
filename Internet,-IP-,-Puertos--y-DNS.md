**INTERNET**

Es la red basada en IP mas grande del mundo. Es un grupo amorfo de computadoras alrededor del mundo, que se comunican entre si usando IP Protocolos

Internet no es propiedad de nadie, pero hay piezas que si.



**DIRECCIONES IP**

Son direcciones únicas asignadas a cada uno de los nodos de la red , a continuación se mencionaran algunas redes y sus posibles usos actualmente:

* ==> Redes que comienzan por 10, 172.16, 172.31 y 192.168 se encuentran sin asignar. Se utilizan para construcción de redes privadas que no se pueden ver en internet

* ==> las redes IPV4 que comienzan por 127 significan el retorno del bucle local ( APUNTAN A LA COMPUTADORA LOCAL)

* ==> Las direcciones 0.0.0.0 siempre se refieren al HOST DE ORIGEN

* ==> Las redes IPV4  que comienzan por 0, se refieren al host en la misma red LAN

* ==> la IPV4 que usa el mismo numero para cada uno de los 4 bytes es de DIFUSION. Paquetes enviados a esta dirección, se reparten en todos los nodos de la red local

Para evitar que hayan conflictos con las direcciones IP de internet, las direcciones IPV4 se asignan a los proveedores de internet por su registro regional de internet.

Debido a la creciente escasez por la demanda de direcciones ip, muchas usan traducción de direcciones red NAT

IP es un protocolo NOAC (No orientado a conexión) responsable de proveer las funciones que permiten liberar un paquete desde una fuente a  un destino sobre un sistema interconectarlo. Una definición mas formal de NOAC, es que no garantiza : 

* Control de flujo
* Controles de secuencia
* Reconocimientos
* No establece una sesion 

IP no garantiza la entrega de datos. No se requiere enviar un aviso de que los datos fueron recibidos. Ni el emisor ni el receptor son notificados cuando se presenta algún problema. El reconocimiento de los packages es responsabilidad del protocolo de transporte del nivel superior.

**PUERTOS**

Las computadoras que poseen IP tienen miles de puertos lógicos. Estos no son medios físicos. Cada uno de los puertos se identifica entre 1 y 65535. Cada puerto tiene un servicio en particular : 

* ==> Puerto 80 es para HTTP (Conexiones Entrantes)

* ==> Puerto entre 1 y 1023 están reservados para servicios "finger" (FTP, HTTP, IMAP)


**DNS**

DNS se introdujo cuando muchos se dieron cuenta que los seres humanos no eran muy buenos recordando direcciones IP. 

DNS es una base de datos distribuida que proporciona un sistema jerárquico de nombres para identificar a cada uno de los equipos de la red de internet.

Utiliza **Resolutores** (Resolvers), **servidores de nombres** (Name Servers) y **Espacio de nombres de dominios** (Domain Name Space)

Un resolver envia una solicitud a un servidor de nombres. Este devuelve la información solicitada, luego dirige la solicitud a otro servidor de nombres o devuelve error.

DNS es una estructura de tipo "árbol", denominada espacio de nombres del dominio. Cada **dominio** o nodo, tiene un nombre asignado y puede contener **subdominios**. El nombre del dominio identifica la posición dentro de la base de datos. Un "." separa cada segmento del nombre de cada nodo de red del dominio DNS.

Ejemplo : Icesi.edu especifica:

* Icesi como subdominio
* Edu como dominio padre

Debe contarse con un servidor DNS encargado del dominio de cada organización. Cada subdominio tiene un nombre único dentro de su dominio padre.

Los nombres DNS están formados por su ruta de ubicación en el árbol DNS, empezando desde el nombre del nodo hasta la raíz (FQDN)

El dominio **raiz** o **root** es administrado por la ICANN ( Nodo origen de la jerarquía DNS y grupo sin animo de lucro)

Los dominios con **Alto nivel o Hight level** agrupan las organizaciones dependiendo del tipo de servicios que ofrecen : 

* COM  
* NET
* ORG
* GOV
* EDU
* MIL

Nota : Las 3 primeras son administradas por **Network Solutions**

En este nivel también se encuentran dominios asignados a países  : 

* Co
* Us
* Ca
* Es

Nota: Con el paso del tiempo se pueden crear nuevos dominios....!