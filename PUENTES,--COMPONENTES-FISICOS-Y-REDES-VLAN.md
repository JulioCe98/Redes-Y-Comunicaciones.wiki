**USO DE LOS PUENTES**

Muchas universidades y dpts tienen sus propias redes LAN para conectar sus propias computadoras personales, servidores y dispositivos como impresoras. Se pueden utilizar varias redes LAN para ello, pero luego surge la necesidad de interacción entre estas y aquí es donde entran los puentes

Las organizaciones pueden tener varios edificios separados por una distancia. Es más económico tener redes LAN por edificio y luego conectarlas mediante puentes y unos enlaces de fibra óptica de larga distancia

Tener varias redes LAN permite manejar la carga. Entre más estaciones haya, menor será el ancho de banda promedio por estación

Dos redes LAN tienen el doble de capacidad que una sola, lo que permite al puente mantener esta capacidad generando confiabilidad (nodo dañado)

Pero los puentes ideales deberían ser transparentes, en la cual no habría necesidad ni de configurar switches o descargar tablas de enrutamiento. Simplemente conectar cables y seguir. Esto es posible gracias a dos algoritmos:

 •	Un algoritmo de aprendizaje hacia atrás para detener el tráfico que se envía a donde no es necesario/n
 •	Un algoritmo de árbol de expansión para romper los ciclos que se forman cuando los switches se conectan entre sí de manera no intencional

**PUENTES DE APRENDIZAJE**

Si la tecnología de LAN es ethernet, los puentes son mejor conocidos como switches ethernet.

Para conectar redes LAN multiderivacion con puentes, se agrega un puente como una nueva estación en cada LAN multiderivacion. Para conectar redes LAN punto a punto mediante puentes, los hubs se conectan a un puente o se reemplazan con un puente para incrementar el desempeño

Cada puente opera en modo promiscuo, es decir, acepta cada una de las tramas que transmiten las estaciones conectadas a cada uno de sus puertos. El puente decide si va a reenviar o desechar cada trama y si requiere enviarla, decide por cuál de los puertos la enviara (esta última se basa en la dirección de destino)

Una forma de implementar es con una gran tabla (hash) dentro del puente. Esta, puede listar cada posible destino y a que puerto de salida pertenece. Cuando se conectan por primera vez los puentes, todo el hash está
a vacío y como no saben dónde se encuentran los destinos utilizan un algoritmo de inundación, es decir:

 •	Todas las tramas que llegan con un destino desconocido se envían por todos los puertos a los que está conectado el puente, excepto por el que llegaron. Luego de esto, los puentes aprenden los destinos y el algoritmo no es necesario aplicarlo de nuevo

El algoritmo que usan los puentes es el de aprendizaje hacia atrás. Como los puentes están en modo promiscuo estos ven todas las tramas que se envían desde cualquier puerto. (Estos pueden saber que máquinas están en x puerto). A su vez, también se registra la hora actual al llegar la trama en el hash.

Un procedo en el puente analiza periódicamente la hash y purga todas las entradas que tengan más de algunos minutos, de esta manera si un equipo se desconecta de la red y se traslada por ejemplo a otro lugar y se vuelve a conectar, en pocos minutos volverá a funcionar con normalidad. Si se desconecta, el trafico destinado a ella se inundará hasta que la maquina envié una trama

El procedimiento de enrutamiento para una trama entrante depende del puerto por el que llegue y la dirección destino:

  •	Si el puerto para la dir destino es el mismo que el origen se desecha la trama
  •	Si el puerto para la dir y el origen son diferentes, se reenvía la trama por el destino
  •	Si se desconoce el puerto destino, se inunda y envía la trama a todos excepto al origen

Un hub conecta todos los puertos entre sí, de modo que la trama que entre por un puerto simplemente se envía por todos los demás.

A medida que llega cada trama se aplica este algoritmo, por lo que se implementa mediante chips VLSI de propósito especial. Como los puentes solo analizan las direcciones MAC para decidir cómo reenviar las tramas, es posible empezar a reenviar tan pronto como llega el campo del encabezado destino, antes de que haya llegado el resto de la trama, siempre y cuando la línea de salida esté disponible). Esto reduce la latencia a través del puente, así como el número de tramas que el puente debe ser capaz de colocar en el búfer. CONMUTACION AL VUELO o ENRUTAMIENTO DE AGUJERO DE GUSANO


**PUENTES CON ARBOLES DE EXPANSION**

Para incrementar la confiabilidad, se pueden usar enlaces redundantes entre puentes. (permite que si se corta un enlace, la red no se dividirá en dos conjuntos o más de equipos). Pero estas redundancias pueden conducir a problemas creando ciclos en la topología.

Una solución es que los puentes se comuniquen entre si y cubran la topología existente con un árbol de expansión que llegue a todos los puentes. Para construir este árbol, los puentes ejecutan un algoritmo distribuido. Los puentes primero tienen que escoger una conexión que sea la raíz del árbol de expansión (cada uno incluye un id basado en su MAC en el mensaje de configuración, junto con el di del puente que creen que es la raíz). Los puentes seleccionan la conexión con el menor id para que sea la raíz. Luego de haber intercambiado suficientes mensajes para esparcir las noticias, los puentes se pondrán de acuerdo en cuál será la raíz

Luego, se construye un árbol con las rutas más cortas de la raíz a los puentes. Para encontrar estas rutas, los puentes incluyen la distancia desde la raíz en sus mensajes de config. Cada puente recuerda la ruta más corta que encuentra desde su raíz. Luego se desactivan los puertos que no forman para de esta

No todos los enlaces están presentes en el árbol. Esto ocurre debido a que al desactiva los puertos se cortan algunos enlaces para evitar ciclos

**REPETIDORES, HUBS, PUENTES, SWITCHES, ENRUTADORES Y PUERTAS DE ENLACE (GATEWAYS)**

La clave para entender estos dispositivos es tener en cuenta que operan en distintas capas. Esto, debido a que los dispositivos utilizan diferentes piezas de información para decidir cómo van a conmutar

El proceso:

•	El usuario genera datos para enviar a un equipo remoto
•	Los datos pasan a la capa de transporte, que le agrega un encabezado (TCP/UDP)
•	La capa de red le agrega su encabezado para formar un paquete de capa de red
•	El paquete pasa a enlace de datos, el cual le agrega un encabezado y una verificación CRC
•	Se entrega la trama a la capa física para su transmisión

Respecto a los dispositivos: 

•	En la capa física se encuentran los repetidores. Estos son dispositivos analógicos que funcionan con señales de los cables a los que están conectados. La señal se limpia, amplifica y pone en otro cable

•	Los hubs poseen varias líneas de entrada que se unen de manera eléctrica. Las tramas que llegan a cualquier línea, se envían por todas las demás. Si llegan al mismo colisionan. No amplifican las señales, las líneas operan a la misma veloc. Son de la capa física

•	En la capa de enlace se encuentran los puentes y switches. Los puentes ofrecen un desempeño muy superior a los hubs, ya que pueden operar las líneas a diferentes velocidades y podría ser con distintos tipos de redes. Si las tramas llegan con más rapidez de los que se pueden transmitir, el puente puede quedar sin espacio en el búfer y empieza a desechar tramas. Pueden diferir en cuanto a longitud de las tramas (errores) , seguridad y calidad de servicio, estas dos últimas respecto a redes LAN ( cifrado en la capa de enlace, prioridades)

•	Los switches son otro nombre de los puentes modernos. La diferencia se relaciona más con la comercialización que con las cuestiones técnicas. Como todas las instalaciones modernas usan enlaces punto a punto, se deben conectar a un switch 

•	Cuando un paquete llega a un enrutador, se quita el encabezado y el terminador de la trama, y se pasa el campo de carga útil de la trama al sw de enrutamiento. Este, usa el encabezado del paquete para elegir una línea de salida. Este sw no ve las dir de las tramas y ni siquiera sabe si el paquete llego por LAN o una línea punto a punto.

•	Las puertas de enlace de transporte conectan dos computadoras que utilizan diferentes protocolos de transporte OAC

•	Las puertas de enlace de aplicación entienden el formato y contenido de los datos y pueden traducir los mensajes de un formato a otro.


**REDES LAN VIRTUALES (VLAN)**


¿Es importante quien está en la red LAN? A los adm de red les guasta agrupar a los usuarios en redes LAN para reflejar la estructura de la compañía más que el diseño físico del edificio.

Un segundo aspecto es la carga. Algunas LAN se utilizan más que otras y puede ser conveniente separarlas

Un tercer aspecto es el tráfico de difusión. Los puentes difunden el trafico cuando no conocen la ubicación de destino. Estas tienen el problema de cuando una interfaz de red se avería o desconfigura y empieza a generar flujos interminables de tramas de difusión. Si la red es mala, algunas de estas tramas provocaran respuesta generando más tráfico. (TORMENTA DE DIFUSION que ocupa toda la LAN)

Debido a que muchas organizaciones realizan cambios organizacionales frecuentemente y es tedioso estar cambiando de lugar a un user, existen las redes VLAN ( LAN VIRTUAL) que se basan en switches diseñados para este propósito. Un adm decide cuantas VLAN habrá, cuales equipos estarán en cada una y cómo será su nombre.

Para que las VLAN funcionen correctamente, es necesario establecer tablas de config en los puentes, indicando cuales VLAN se pueden acceder a través de que puertos. 

Los campos VLAN solo los utilizan los puentes y los conmutadores, no las máquinas de los usuarios.  Además para utilizar VLAN, los puentes deben tener soporte para VLAN
