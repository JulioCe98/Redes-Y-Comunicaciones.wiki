Las instancias de la clase InetAddress no se crean utilizando directamente los constructores de la clase, sino utilizando factory metidos disponibles dentro de la definición de la clase.

Son estáticos, es decir, devuelven una instancia de esa misma clase. Los siguientes métodos devuelven una instancia de la clase InetAddress : 

* **static InetAddress getLocalHost() throws  UnknownHostException**
```
Este metodo devuelve un objeto InetAddress correspondiente a la maquina local. En algunos casos la dirección loopback ( 127.0.0.01)
```

* **static InetAddress getByName(String host) throws UnknownHostException**
```
Este metodo devuelve un objeto InetAddress para el host especificado en el param host. Este, puede especificarse por su nombre o direcciones IP
```

* **static InetAddress[]getAllByName(String host) throws UnknownHostException**
```
Devuelve un arreglo de objetos InetAddress correspondiente a cada una de las IP conocidos por el nombre de host especificado
```


***
**INTROSPECCION : METODOS DE INSTANCIA**

La clase InetAddress permite utilizar métodos no estáticos, los cuales permiten obtener información de un objeto InetAddress:


* **byte[] getAddress()**
```
Devuelve un arreglo de bytes correspondientes a la IP representada por el objeto InetAddress

El arreglo esta en NETWORK BYTE ORDER, esto, el byte mas alto primero
```

* **String getHostName()**
```
Devuelve el nombre del host representado por el objeto InetAddress. Si no se conoce , se hace un intento por buscarlo por el DNS

Algunas búsquedas pueden ser denegadas por los firewall.
```
* **String gethostAddress()**
```
Devuelve la IP del host representado por el objeto InetAddress como una cadena
```
* **boolean isMulticastAddress()**
```
Permite saber si el objeto InetAddress representa una IP multicast (Clase D) ( si el primer byte de la dir esta entre 224 y 239)
```
* **String toString()**
```
Devuelve una cadena que contiene el nombre del nodo y la IP
```
* **boolean equale( Object other)**
```
Devuelve TRUE si el objeto InetAddress sobre el que se invoca tiene la misma dir IP que el otro nodo (host), especificado en el param other.
```
***
**Excepciones**


```
* **UnknownHostException** : El host no pudo identificarse

* **SecurityException** : Si el security manager no permite una operación especifica ( denegación del firewall)
```

**NOTA**: Por defecto el securityManager no se encuentra activado, para activarlo usamos (SecurityManager manejadorSec = System.getSecurityManager())
```
Para saber si el SecManager esta activado para una app, se usa el método getSecurityManager() el cual devuelve nula si no hay establecido un administrador de seguridad
```

***
**CLUSTER**

Varios equipos cada uno con su propia IP están asociados a un mismo nombre DNS . Generalmente se configuran para asegurar la prestación de servicios al usuario y para hacer lo que se denomina balanceo de carga