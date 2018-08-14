
PROTOCOLOS

Recordando lo que es un protocolo, son aquellas reglas que definen las conexiones en la red. Es lo que permite que el INTERNETWORKING se cumpla al pie de la letra. En pocas palabras, son los que nos ayudan a tener conexiones estables y seguras.

Debemos mencionar que existe una serie de pasos que llevan a cabo los protocolos para el intercambio de información, la definire a continuación:

EMISOR : Procede a fragmentar la información, luego les agrega la respectiva dirección origen-destino, en suma a esto procede a enviar estos fragmentos a la adaptadora de red, la cual se encargara de pasarla a la red

RECEPTOR : Se procede a extraer los fragmentos de la red con ayuda de la tarjeta adaptadora. luego en este proceso se van eliminando ciertos datos de origen-destino innecesarios. Este, luego se encarga de , con ayuda de un buffer, armar el "rompecabezas", que luego se traduce a un formato aceptado por la aplicación con la que el usuario esta interactuando en este momento

Para que el lector se haga una idea mas adecuada, con un ejemplo trataremos de adecuar la situación. Cuando tu por ejemplo envias una carta por correo electrónico, en alguna parte debe llegar esta y los demás correos provenientes de miles de personas. El controlador se encargara de enviar uno por uno ( como en el caso de fragmentar) , permitiendo que la red no colapse. Ahora cuando llega a tu correo, ya se ha pasado por toda la conexión, luego los servidores de correo electrónico extraen el mensaje de la red, lo colocan con tu dirección de bandeja de correo, y finalmente tu felizmente puedes ver el mensaje que te han enviado desde cualquier parte del mundo. El proceso suena fácil, pero es mas complicado de lo que parece.


MODELO DE REFERENCIA OSI


El modelo OSI es el sistema de interconexión de sistemas abiertos. OSI identifica las capas involucradas en el sistema, las funciones y las responsabilidades de cada una de ellas. Este modelo esta compuesto por 7 etapas definidas a continuación:

7 APLICACION
6 PRESENTACION
5 SESION
4 TRANSPORTE
3 RED
2 ENLACE DATOS
1 FISICO

PRIMERA CAPA, FISICA

El nivel fisico se encarga de establecer el circuito físico para que la información pueda trasladarse a través de el. Se debe tener en cuenta que este nivel debe saber : 

* las respectivas descripciones del cableado por la que esta compuesto el circuito físico
* Numero de los pines de los respectivos conectores
* Como se conecta el cable a la tarjeta adaptadora de red
* La tecnica de transmisión : Radioseñal, Onda electromagnética o señal lumínica


Nota: Es importante resaltar la belleza de la transmisión de los datos, ya que es maravilloso y a la ves increíble el saber que envias datos a través de ondas lumínicas o sonoras. Es parte de la magia de la informatica!


SEGUNDA CAPA, ENLACE DE DATOS

La capa de enlace de datos se encarga de proporcionar una transmisión libre de errores y de realizar el acceso al medio de comunicaciones. Esta capa maneja TRAMAS, las cuales son estructuras lógicas que permiten adicionar datos a ellas. 

Esta capa , envia las tramas desde el nivel de red al físico, empaquetando los bits en bruto. En caso de que estas se averíen durante el envío, se procederá a su retransmision.


TERCERA CAPA, RED

Esta capa es la responsable del direccionamiento de los mensajes, la conversión de las direcciones y nombres lógicos a direcciones físicas . En suma a esto, determina también los enrolamientos desde el origen al destino.

Este nivel maneja DATAGRAMAS, estos son bloques de datos enviados a través de los distintos niveles de capas del modelo OSI.

Ademas, se encarga de administrar problemas de tipo trafico de red.

CUARTA CAPA, TRANSPORTE

Este nivel establece, controla y libera las conexiones de transporte. A su vez, maneja paquetes o Segmentos.

El, aísla las capas mas altas de los detalles relativos a los servicios de comunicaciones. Adicionalmente, asegura que los paquetes se entreguen sin errores, secuencialmente y sin perdidas o duplicaciones.

También divide los paquetes grandes en varios pero los pequeños los anexa en uno solo grande.

QUINTA CAPA, SESION

Esta capa establece y termina la relación de comunicación en forma ordenada ( Servicio de administración de la sesión) 


Una sesión se establece cuando un equipo necesita de otro. Ademas, esta capa realiza:

* el reconocimiento de nombres y funciones tales como la seguridad.

* Sincronización entre las tareas de usuarios, colocando puntos de control en el flujo de datos ( por si la red falla, solo reenviar los datos faltantes)


SEXTA CAPA, PRESENTACION

Este nivel tiene que ver con el formato de los datos intercambiados. También es llamado como "El traductor de la red".

Tambien, permite que el usuario no se entere de las dificultades que puedan existir cuando:

* Se halle diferentes longitudes de palabra
* Distintos códigos de caracteres en el origen
* Distintas formas  de representación de la informacion


SEPTIMA CAPA, APLICACION

Este nivel se encarga de utilizar las herramientas de interacción entre el usuario y el software que junto con el hardware permiten que esto sea posible.


TCP/IP (Transmission control protocol / internet protocol) 

Es un grupo de protocolos aplicados a redes LAN y WAN. Permite conectar diferentes computadoras con diferentes sistemas operativos a redes no heterogéneas.

Este modelo, proporciona una solución al problema de como intercambiar datos entre dos sistemas conectados a la misma intranet pero en diferentes redes fisicas

Se debe tener en cuenta que es un GRUPO DE PROTOCOLOS, abarcando

* FTP (File Transfer Protocol) 
* SMTP (Simple Mail Transfer Protocol)
* ICMP (Internet Control Message Protocol)
* SNMP ( Simple Network Management Protocol )
* BGP ( Border Gateway Protocol)
* UDP ( User Datagram Protocol)

Podemos identificar cuatro niveles en este modelo:

* Nivel de enlace ( nivel de interfaz de red) : Se encuentra conformado por la tarjeta de red correspondiente al computador y el software necesario para enlazar la tarjeta al Sistema Operativo, las cuales en conjunto manejan el intercambio de datos.

* Nivel Red ( interred) : Se encarga del movimiento de los paquetes a través de la red. A su vez, los protocolos de este nivel proporcionan servicios que permiten que los datos se intercambien entre equipos residentes en múltiples redes

* Nivel Transporte

* Nivel de Aplicación

