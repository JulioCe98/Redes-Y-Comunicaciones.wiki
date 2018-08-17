
Para introducir esta sección , ambos modelos están basados en el concepto de una pila de protocolos independientes. Las capas por encima de la de transporte (Incluyéndola) se encuentra allí para proporcionar un servicio de transporte independiente, entre dos extremos cualesquiera de la red.

En ambos modelos, las capas que se encuentran arriba de la de transporte son usuarias orientadas a la aplicación del servicio de transporte

En el **modelo OSI** existen 3 conceptos fundamentales : 

* **Servicios**
* **Interfaces**
* **Protocolos**

Cada capa desempeña ciertos servicios para la capa que se encuentra exactamente sobre ella. Las **INTERFAZ**  de una capa , indica a los procesos superiores como pueden acceder a ella. La capa es independiente en decidir que protocolos de iguales debe utilizar.

La capa de **Interred** del modelo TCP/IP ofrece dos únicos servicios : 

* **Send IP Packet**
* **Receive IP Packet**

Los protocolos del modelo OSI están ocultos de una mejor forma que el modelo **TCP/IP**.

**Un poco de historia:**

* El **modelo OSI** se ideo antes de inventar los protocolos correspondientes. Eso significaba que el modelo no estaba orientado hacia un conjunto especifico de protocolos, sino que se realizo de manera general. Una gran desventaja fue que los diseñadores no sabían que colocar en cada una de las capas.

* En un principio  la capa de **Enlace de Datos** trabajaba con redes Peer to Peer. Cuando se originaron las de difusión , se inserto una nueva subcapa al modelo.

* Con **OSI** las personas empezaron a construir redes, pero estas no coincidían con las especificaciones de los servicios requeridos, de modo que tuvieron que integrar el modelo de subcapas convergentes que permitirían cubrir esas diferencias.


* Con **TCP/IP** primero llegaron los protocolos y el modelo consistía en una sola descripción de protocolos existentes. No hubo problema para que ellos se ajustaran al modelo, pero ese no encajaba en ninguna otra pila de protocolos ( Ademas, no era útil para describir redes que no fueran TCP)

* En suma a lo anterior, el **numero de capas** era una diferencia notable. 

* Existe otra diferencia en el área de la comunicación sin conexión frente a la comunicación orientada a conexión. **OSI** soporta ambos tipos de comunicación en la capa de red, pero solo la comunicación orientada a conexión en la capa de transporte. **TCP/IP** solo soporta un modelo en la capa de red ( Sin Conexión) pero soportaba ambos en la capa de transporte de modo que se tiene una alternativa importante para protocolos simples de peticiones y respuesta.


**CRITICAS AL MODELO OSI**

* 1) **Mala Sincronización**

Para cuando apareció OSI , TCP ya estaba en la mayoría de universidades que hacían investigación. Los distribuidores no querían distribuir otra pila de protocolos, sino hasta que se vieron obligados

* 2) **Mala Tecnologia** 

Tanto el modelo como los protocolos poseen fallas. Capas como sesión y presentación están casi vacías pero la de datos y red están casi llenas. Los modelos y definiciones eran complejas y difíciles de implementar

* 3) **Malas Implementaciones** 

Las implementaciones fueron pesadas , lentas y enormes. OSI era asociado con mala calidad. TCP/IP era muy buena y usada por muchas personas

* 4) **Malas Políticas**

Se creia que OSI era una invención del gobierno, el cual trataba de obligar a los investigadores y desarolladores a adaptarse a un estándar "técnicamente inferior"

**CRITICAS A TCP**

* 1) **TCP/IP** no diferenciaba con claridad los conceptos de servicios , interfaces y protocolos

* 2) **TCP/IP** no sirve mucho de guía para diseñar modernas redes que utilizan nuevas tecnologías

* 3) **TCP/IP** no es general y no es apropiado para describir cualquier fila de protocolos ( aparte de ella misma) 

* 4) **La capa de enlace** en realidad es una interfaz entre la de red y enlace de datos

* 5) **TCP/IP** no distingue entre la capa física y la de enlace de datos. La física trata sobre la transmisión ( Como se hace?, por donde se hace?). La de enlace limitaba el inicio y el fin de las tramas, ademas de transmitirlas de extremo a extremo de la conexión con grado de confiabilidad

* 6) Muchos protocolos fueron **creados dependiendo las necesidades del momento**


