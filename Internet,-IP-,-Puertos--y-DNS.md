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