**RAID5**

EL RAID5 es la división de discos con paridad. Con esta técnica, necesitará un mínimo de tres unidades de disco duro para configurar la tolerancia a fallos. La Administración de discos dimensiona los volúmenes en estas unidades de manera idéntica.

RAID 5 es esencialmente una versión mejorada de RAID 1, con la adición clave de tolerancia a fallos. La tolerancia a fallos garantiza que el fallo de una sola unidad no anule todo el conjunto de unidades. En su lugar, el conjunto continúa funcionando con las operaciones de disco dirigidas a los volúmenes restantes del conjunto.

*Bloques*

los bloques son espacios dentro del disco donde se gaurdara la metadata de los videos, ya sea nombre del video, duracion del video y tamaño en milisegundos del video, estos bloques con su data en bits podra generar los bits de paridad por bloque para aseguarar su posible recuperacion en caso de una perdida de datos.

*Discos*

Los discos son un conjunto de bloques de igual tamaño y numero de bloques por disco, se crearon 4 discos, donde en cada disco se guardara un bloque para almacenar la paridad y asi si un disco presenta fallos poder recuperar los datos perdidos gracias a los bits de paridad, estos discos crearan una carpeta por disco donde geneara archivos .txt que representaran los bloques donde se almacenara informacion, como los videos fragmentados y la metadata de los videos.


**Controller Node**


Para poder  estar llevando  y trayendo instrucciones  se necesita una herramienta   que esté escuchando  las solicitudes  para enviar a traerlas a Los discos RAID5.
 
 Se crea un  creo un seridor,  que escucha  solicitudes de la palicación de prueba Odissey Media Player  mediante  comunicacíon JSON, donde  por la herramienta  de JSON for Modern C++,  se creó una  interfaz de comunicación  en donde 
se pueden hacer   consultas  y solicitudes  como:
* Agregar video: ,Esta solicitud  le lleva al Server mediante un mensaje d texto plano   departe de la aplicación  y le toca al  servidor  comunicarse con los discos  para que  se cree un  espacio  para realizar el almacenamiento del data en la Base de datos  tipo RAID 5.

* Eliminar Video: Solicitud de entrada que activa la comunicación del server  con los discos para que libere el espacio que  está ocupando  el video.

* Agregar metadata y/o update : Al servidor  le llega una cadena de JSON  con  modificaciones para realizar a un video  que se va a invocar por  parte del server mediante la metadata ya existente  y a la que se le va a hacer update pasterior.

* Buscar un video por metadata: Con el metadata que le llega al servidor este  conecta con el nodeDisk, en  donde va a comparar  si  entre el metadata que se ha almacenado se encuentra el que llego desde la aplicación  hacia el Crontroller Node

*  Reproducir un video por streaming: Se obtiene el video  que se desea reproducir y se proyecta en la app.


Tambien  a su vez  El node controller    cumple un rol de gestionar  la distribución del data en los  discos, esto  porque que es el encargado de enviar a los discos, Se crea un  XOR, que es el  encargado de calcular los bits de paridad de  los bloques que se  se van a crear en los discos.

**Document**

Esta clase es un registro NoSql, cada vez que un video es subido, se crea una instancia de esta clase con la informacion basica de los videos(MetaDATA) y es enviada a a los discos donde se almacenara dentro de los bloques extrayendo los datos y escribiendolos en los .txt de los bloques dentro de cada disco, esta clase será una dependencia del controllerNode, ya que accedera a estos datos apra realizar una busqqueda a una coleccion de documentos, comprabando si el video existe o no mediante getters de informacion del video, como el nombre, fecha o longitud de video.

**Collection**

En esta clase se almacenaran los documentos mediante un arreglo y tendra un metodo que se encargara de realizar la busqueda por metaData dentro del arreay para asi determinar si el archivo existe y de ser asi el video tambien y se podra acceder a el para abrirlo.








