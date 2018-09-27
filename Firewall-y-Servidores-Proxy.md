***
**#FIREWALL**

Hoy en dia existen miles de personas que experimentan altos niveles de curiosidad en internet. Para mantenerlos fuera, a menudo es útil configurar un punto de acceso a una red local y verificar el trafico dentro y fuera de este acceso.

El firewall es parte del enrutador  que conecta la red local. El es responsable de inspeccionar cada paquete que ingresa o sale de su interfaz de red. Puede decidir si aceptar o rechazar de acuerdo a ciertas reglas. Un ejemplo de rechazo es saber si la red fue intervenida por hackers anteriormente.
```
Operan en la **capa de transporte**
```

***
**SERVIDORES PROXY**

Los servidores proxy se relacionan con los cortafuegos. Estos pueden actuar como intermediarios entre las conexiones directas al mundo exterior. Se pueden usar para servicios FTP. 

Una ventaja es que son mas difíciles de vulnerar , ya que los servidores externos solo ven el servidor proxy 
```
Operan en la **Capa de aplicación**
```
El acceso a internet puede controlarse estrictamente mientras que todo el acceso a internet se reenvié a través de estos servidores. Pueden denegar el acceso a unas paginas pero a otras no.

Cuando se solicita un archivo desde un server web, el proxy verifica si el archivo se encuentra en la **cache**. Si el archivo no esta, lo recupera, lo reenvía al solicitante y lo almacena en esta memoria para la siguiente vez que solicite de el. 

Un problema de los proxy es su incapacidad para hacer frente a unos pocos protocolos  ( generalmente los mas nuevos). 
***