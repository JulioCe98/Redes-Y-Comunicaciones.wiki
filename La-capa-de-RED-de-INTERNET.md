***
**HISTORIA**

Cada desarrollador de protocolos, debe por lo menos conocer los siguientes principios:

**I Asegurarse de que funciona** : No terminar el diseño hasta que múltiples prototipos se hayan comunicado entre si de manera exitosa

**II Mantener la simplicidad** : Utilizar la opción mas simple. Si una característica no es esencial descarta

**III Elegir opciones claras** : Elegir una sola opción si hay varias maneras de realizar la misma tarea

**IV Explotar la modularidad** : Tener pilas de protocolos, cuyas capas sean independientes entre si

**V Prevenir la heterogeneidad** : Diseño de red simple, general y flexible

**VI Evitar las opciones y parámetros estáticos** : Si hay parámetros inevitables, es mejor hacer que el emisor y el receptor negocien un valor 

**VII Buscar un buen diseño no es necesario que sea perfecto** : No todos los diseños manejan algún tipo de caso especial. En lugar de desarmarlo, debe dejar que esa parte la resuelvan las personas con "requisitos extraños"

**VIII Ser estricto cuando envíe y tolerante cuando reciba** : Enviar paquetes que cumplan rigurosamente con los estándares , pero esperar paquetes que tal vez no los cumplan y lidiar con ellos

**IX Pensar en la escalabilidad** : No pensar en BD centralizadas de ningún tipo y la carga se debe balancear de manera mas equitativa posible ( si y solo si el sistema debe manejar millones de hosts y usuarios)


***
**ENTRANDO EN LA CAPA DE RED**

La internet puede verse como un conjunto de redes o sistemas autónomos interconectados. No existe una estructura real pero existen las redes troncales denominadas **Backbones** principales. Estas:
```
I se construyen a partir de lineas de alto ancho de banda y enredadores rápidos.

II Las mas grandes de estas redes a las que se conectan todo el resto para llegar a internet se llaman **Redes de nivel I**

III Conectados a las redes troncales están los ISP

```

Internet esta unido gracias al protocolo **IP**. (IP se diseño desde el principio con la interconexión de redes en mente)

La comunicación en internet funciona de la siguiente manera:

```
1) La capa de transporte toma flujos de datos y los divide par enviarlos como paquetes IP ( pueden ser de 64 Kbytes c/u)

2) Los enredadores IP reenvían cada paquete a través de internet a lo largo de una ruta de un enrutador a otro hasta llegar al destino

3) En el destino, la capa de red entrega los datos a la capa de transporte , que a su vez los entrega al proceso receptor.

4) Cuando llegan al destino, la capa de red los vuelve a ensamblar para formar data gramas originales

```

***

**Protocolo IPv4**

Un datagrama IPv4 consiste en 2 partes :

```
1) Encabezado (parte fija de 20 bytes y una parte opcional de long variable)
2) Cuerpo o carga útil

**Nota : los datos se transmiten en orden de izquierda a derecha y de arriba hacia abajo, comenzando por el bit de mayor orden del campo Version.
``` 

I El campo **Version** : lleva el registro de la versión del protocolo al que pertenece el datagrama

II **Campo servicio diferenciado** : Distingue entre las diferentes clases de servicios

III **Campo tipo de servicio** : Contaba con 3 bits para indicar la prioridad y 3 bits para indicar si a un host le preocupaba mas el retardo


III **Campo long total** : Incluye todo el datagrama ( encabezado y datos (long max 65535))

III **Campo Identificación** : Es necesario para que el host de destino determine a que paquete pertenece un fragmento recién llegado

IV **Desplazamiento del fragmento** : Indica a que parte del paquete actual pertenece este fragmento.

V **Campo TTL** : Tiempo de vida , es un contador que se utiliza para limitar el tiempo de vida de un paquete. Se decrementa en cada salto, esto evita que los paquetes anden vagando eternamente.

VI **Campo Dirección de origen y Dirección de destino** : Indican las direcciones IP de las interfaces de red de la fuente y destino

VII **Campo Opciones** : se diseño para proporcionar un recurso que permitiera que las versiones subsiguientes del protocolo incluyeran información que no estuviese en el diseño original

VIII **Opción seguridad** : indica que tan secreta es la información

IX **Opcion de Enrutamiento estricto desde el origen** : proporciona la ruta completa desde el origen hasta el destino como una secuencia de direcciones IP

X **Opcion Enrutamiento libre desde el origen** : requiere que el paquete pase por los enredadores indicados en la lista

XI **Opcion de registrar ruta** : indica a cada enrutador a lo largo de la ruta que adjunte su dirección IP

XII **Opcion estampa de tiempo** : es como la opción de registrar ruta  


***
**SUBREDES**

Dividir el bloque de direcciones en varias partes para uso interno en forma de múltiples redes, pero actual como una sola red para el mundo exterior. Lo anterior es la definición de **subredes**

***

**IPV6**

Como IPv4 estaba cerca de quedarse sin direcciones. La única solución fue cambia a direcciones mas grandes IPV6 (utilizando direcciones de 128 bits)

Antes de establecer IPV6, se recibieron múltiples propuestas incluyendo:

1) Operar TCP sobre CLNP , el protocolo de capa de red diseñado para OSI. (direcciones de 160 bits)


***
**VENTAJAS DE IPV6**

```
i) Ipv6 tiene direcciones mas largas que IPv4 (128 bits)

ii) IPv6 simplifica el encabezado. Solo contiene 7 campos en comparación con los 13 de IPv4. Este cambio permite a los enredadores procesar los paquetes con mas rapidez 

iii) Soporte mejorado para las opciones. Los campos que que antes eran requeridos ahora so opcionales

iv) Gran avance en la seguridad. 

v) Enfasis en la calidad del servicio
```


***
**Encabezado principal de IPv6**

El campo **Version** siempre es 6 para IPv6 y 4 para IPv4

El campo **Servicios diferenciados** se utiliza para distinguir la clase de servicio para los packages con distintos requerimientos de entrega en tiempo real

El campo **Etiqueta de flujo** proporciona el medio para que un origen y un destino marquen grupos de paquetes que tengan los mismos requerimientos y que la red deba tratar de la misma forma, para formar una seudoconexion.

El campo **Longitud de carga útil** indica cuantos bytes van después del encabezado de 40 bytes

El campo **Siguiente encabezado** revela el secreto. La razón por la que pudo simplificarse el encabezado es que puede haber encabezados adicionales de extension opcionales

El campo **Limite de saltos** se usa para que los paquetes no vivan eternamente

Campos **Direccion de origen y Dirección de destino** 


***
**Encabezados de extension**

Estos encabezados se pueden usar para proporcionar información adicional, pero codificada de una manera eficiente. Existen 6 tipos de encabezados : 

1) Opciones salto x salto
2) Opciones de destino
3) Enrutamiento
4) Fragmentacion
5) Autenticacion
6) Carga útil de seguridad cifrada

Algunos encabezados tienen formato fijo, otros contienen un numero variable de opciones de longitud variable.En estos, cada elemento esta codificado como una tupla <tipo, longitud , valor> : 

**Tipo** : es un campo de 1 byte que indica la opción de la que se trata. Los 2 primeros bits indican a los enredadores, lo que tienen que hacer.  Posibilidades son : omitir la opción, descartar paquete, descartar y enviar devuelta el paquete ICMP, descartar pero no enviar el paquete ICMP para direcciones multidifusion

**Longitud** : también es un campo de 1 byte e indica la longitud del valor (0 a 255 bytes ). 

**Valor** es cualquier info requerida de hasta 255 bytes

```
1) Como todos los encabezados de extension, estos comienzan con un byte que indica el tipo de encabezado que sigue. 

2)le sigue un byte que indica la long del encabezado salto x salto en bytes excluyendo los primeros 8 bytes que son obligatorios

3) Siguientes 2 bytes indican que esta opción define el tamaño del datagrama (code 194) y que el tamaño es un numero de 4 bytes

4) Ultimos 4 bytes indican el tamaño del datagrama.

5) No se permiten tamaños menores a 65536 bytes , pues el primer enrutador descartara el paquete y devolverá un mensaje ICMP de error.

```

Datagramas que usan este encabezado de extension se llaman **JUMBOGRAMAS**. Son importantes para el uso de supercomputadoras que deben transferir con eficiencia GB de datos a través de internet.


***

**Protocolos de control en internet**

Internet posee varios protocolos de control complementarios que se utilizan en la capa de red, como ICMP, ARP y DCHP

**ICMP**

Los enredadores supervisan el funcionamiento de internet. Cuando ocurren fallas inesperadas durante el procesamiento de un paquete en un enrutador, el protocolo ICMP informa sobre el evento al emisor. Este protocolo, también se utiliza para probar internet.

```
DESTINATION UNREACHABLE : no se pudo entregar el paquete

TIME EXCEEDED : el tiempo de vida llego a cero (uso en el traceroute)

PARAMETER PROBLEM : campo de encabezado invalido

SOURCE QUENCH : paquete regulador

REDIRECT : enseña a un enrutador la geografia

ECHO AND ECHO REPLY : verifica si una maquina is alive

TIMESTAMP REQUEST/REPLY : igual que la de echo, pero
con marca de tiempo

ROUTER ADVERTISEMENT/SOLICITATION : busca un enrutador cercano
```

**ARP**

Cuando se necesita por ejemplo saber quien tiene x dirección IP, se hace un proceso de pregunta y respuesta. A este protocolo se le denomina ARP.

Una ventaja de usar ARP en lugar de archivos de configuración es su simpleza. El admin del sistema solo tiene que asignar a cada maquina una dir IP y decidir respecto a las mascaras de subred. ARP se hace cargo del resto


**DHCP**

Como ARP necesita que cada host tenga configurada su dirección IP, resulta muy tedioso y se origino el protocolo DHCP. Con DHCP, cada red debe tener un servidor DHCP responsable de la configuración. 

Al iniciar una computadora, esta tiene integrada una dirección Ethernet u otro tipo de dirección de capa de enlace de datos en la NIC, pero no cuenta con dir IP. De forma parecida al ARP, el hosts difunde una solicitud de una dirección ip en su red. Para ello usa un paquete llamado **DHCP DISCOVER** . Este, llega al servidor DHCP , y este asigna una dirección IP libre y la envía al host en un paquete DHCP OFFER. (para que esto pueda funcionar incluso cuando los host no tienen dir IP, el server identifica a un hosts mediante su dir Ethernet)

Se utiliza una tecnica denominada **arrendamiento** para que no se desperdicien direcciones ip si no se están utilizando. Suele asignarse direcciones ip por x tiempo, y justo antes de que expire el hosts debe pedir una renovación al DHCP. Si no puede hacerla o la rechaza, tal vez el host ya no pueda usar la dir IP que recibió antes