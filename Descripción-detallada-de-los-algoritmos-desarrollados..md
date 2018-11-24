**RAID5**

EL RAID5 es la división de discos con paridad. Con esta técnica, necesitará un mínimo de tres unidades de disco duro para configurar la tolerancia a fallos. La Administración de discos dimensiona los volúmenes en estas unidades de manera idéntica.

RAID 5 es esencialmente una versión mejorada de RAID 1, con la adición clave de tolerancia a fallos. La tolerancia a fallos garantiza que el fallo de una sola unidad no anule todo el conjunto de unidades. En su lugar, el conjunto continúa funcionando con las operaciones de disco dirigidas a los volúmenes restantes del conjunto.

*Bloques*

los bloques son espacios dentro del disco donde se gaurdara la metadata de los videos, ya sea nombre del video, duracion del video y tamaño en milisegundos del video, estos bloques con su data en bits podra generar los bits de paridad por bloque para aseguarar su posible recuepracion en caso de una perdida de datos.

*Discos*

Los discos son un conjunto de bloques de igual tamaño y numero de bloques por disco, se crearon 4 discos, donde en cada disco se guardara un bloque para almacenar la paridad y asi si un disco presenta fallos poder recuperar los datos perdidos gracias a los bits de paridad, estos discos crearan una carpeta por disco donde geneara archivos .txt que representaran los bloques donde se almacenara informacion, como los videos fragmentados y la metadata de los videos.