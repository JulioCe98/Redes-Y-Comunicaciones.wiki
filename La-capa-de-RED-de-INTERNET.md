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



