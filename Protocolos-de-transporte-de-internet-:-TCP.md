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



