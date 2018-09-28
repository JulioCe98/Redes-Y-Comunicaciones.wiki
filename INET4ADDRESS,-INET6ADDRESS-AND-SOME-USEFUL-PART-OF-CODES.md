***
**Inet4Address & Inet6Address**

Son usadas para distinguir las versiones Ipv4 e Ipv6.

```
public final class Inet4Address extends InetAddress
public final class Inet6Address extends InetAddress

```

La clase Inet6Address agrega un nuevo método que no esta presente en la superclase : 

public boolean isIpv4CompatibleAddress()
```
este metodo retorna true si y solo si la dirección es escensialmente IPV4 cubierta en un contenedor IPV6, lo cual significa que solo sus últimos 4 bytes son diferentes de 0

0:0:0:0:0:0:0:xxxx

Si cumple la anterior condición, se pueden extraer los últimos 4 bytes del arreglo retornado por getBytes() y usar estos datos para crear un Inet4Address (raramente se necesita hacer esto).
```

***
**LA CLASE NetworkInterface **

1. Representa una dirección IP local. Puede ser una interface física ( como una tarjeta Ethernet adicional, comunes en firewalls and routers) o virtual unido al mismo hardware físico.

2. Provee metodos para enumerar todas las direcciones locales, independientemente de la interface, permitiendo crear objetos del tipo InetAddress ( pueden ser usados para crear sockets, server socket, entre otras)

***

**FACTORY METHODS**

i **public static NetworkInterface getByName(String name) throws SocketException**

retorna un objeto del tipo NetworkInterface repesentando la interface de red con ese nombre en particular ( si no existe alguna interface asociada a ese nombre, retorna NULL)

Puede arrojar una excepción del tipo SocketException mientras se localiza una interface de red relevante , pero no es muy probable que suceda

eL formato de los nombres depende de la plataforma. En típicos sistemas Unix , la interface Ethernet tiene la forma : 

```
* eth0
* eth1
* etc
```

La dirección LOOPBACK es probablemente llamada "Lo". En windows , los nombres son cadenas como "CE31" o "ELX100" que son derivados del nombre del vendedor y el modelo del hardware en interfaces de red particulares


ii **public static NetworkInterface getByInetAddress (InetAddress address) throws SocketException**

Este metodo retorna un objeto de tipo NetworkInterface representado la interface con la dirección IP especificada ( sino la encuentra, retorna NULL)

Si algo durante la búsqueda sale mal , salta la excepción SocketException


iii **public static Enumeration getNetworkInterfaces() throws SocketException**

Retorna un java.util.Enumeration listando todas las interfaces de conexión presentes en el host local.

***


**GETTER METHODS**

i **public Enumeration getInetAddresses()**

Una interface de conexión puede estar relacionada a mas de una dirección IP ( no es común, pero puede pasar). Retorna  un java.util.Enumeration que contiene un objeto del tipo InetAddress por cada dirección IP a la que la interface se encuentre relacionada.

ii **public String getName()**

Retorna el nombre de un objeto NetworkInterface , como "etho0" o "Lo"

iii **public String getDisplayName()**

Retorna un nombre mas amigable del objeto NetworkInterface, usualmente "Ethernet Card0", entre otras.

***

**ALGUNOS PROGRAMAS UTILES**

i **SPAMCHECK**

Muchos servicios monitorean hoy en día a sus clientes de forma tal que les pueden informar si un host intenta acceder a ellos , revisando si es un "spammer" conocido o no. Estos servicios deben reaccionar de forma rápida, tener capacidad para almacenar en cache, tener balanceos de carga , etc

El algoritmo para saber si es o no un spammer es  : 
```
1) Invertir los bytes de la dirección
2) Agregue el servicio del "blackhole" o lista negra
3)Buscar, si se encuentra es un spammer
```

Si se utilizan estas técnicas, se debe tener en cuenta los cambios en las políticas de la lista negra. Ademas, se debe tener cuidado con los ataques DDOS originados principalmente para tumbar los servidores que contienen estas listas.

ii **PROCESSING WEB SERVER LOGFILES**

los registros de servidor rastrear los hosts que acceden al sitio web. Por defecto, los registros reportan las direcciones ip del sitio que se conecto al servidor. Sin embargo se puede obtener mas información , por ejemplo los HostName. Usualmente se pueden almacenar las direcciones IP y mas adelante se convierten a hostnames.

Ahora bien, es necesario utilizar grupos de hilos. En unos pocos días se pueden generar archivos con miles de lineas. El uso de hilos permite que los archivos se procesen en paralelo, lo que supone un gran ahorra de tiempo

***


 