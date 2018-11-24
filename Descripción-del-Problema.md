**TECMFS**

La idea general del proyecto  es  realizar una aplicación   que sea capaz  de tener su  propia  estructura de almacenamiento de  videos, es decir que no solo funcione  como un reproductor,   sino  tembién  tenga  un enfoque  relacinado con la plataforma de  you tube, donde haya  un servidor  que sea el intermediaro entre la aplicación  y los datos que se van a almacenar.

 El fin de este trabajo es hacer que el desarrollador  sea capaz de crear,  basandose en un modelo de bases de datos NOSQL,  un tipo de estructura  que se escargue de gestionar  los  archivos  que por parte del reproductor se puedan almacenar, editar, borrar ,  modificar su medatada y  posteriordad  se consulten  mediante el  reproductor del video. 

Se  deberán implementar una varidad de  estructuras las cuales  sigan los patrones de almacenamiento de  un sistema RAID 5 tal y como se muestra en la siguiente  imagen: 
![](https://github.com/0Zeph0/Progra-3---TECMFS/blob/Images/raidcinco.png)

Dicha logica  se deberá acceder para ser consultada mediante una App que se le va a instalar a cada disco, esta app será el TECMFS-Disk,esta será la responsable de  que  se haga una correcta distribución  de memoria, por bloques  y sectores.




