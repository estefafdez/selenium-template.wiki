## Importar un proyecto Maven en Eclipse. 

En Eclipse podemos crear un proyecto Maven nuevo o trabajar con uno ya creado e importarlo a nuestro IDE. Para importar un proyecto ya creado tenemos que seguir los siguientes pasos: 

- Hacemos click en File -> Import
- Seleccionamos Maven y hacemos click en Existing maven project.
- En el botón de examinar, buscamos la carpeta del proyecto (tener en cuenta que tenemos que seleccionar aquella carpeta donde se encuentra el POM). 
- Cuando seleccionemos la carpeta, haremos click en aceptar. 
- Para comprobar que el proyecto se va a añadir bien, tenemos que ver el POM mostrado en la vista de importación del proyecto. 
- Hacemos click en aceptar e importamos. 

Una vez que termine de importar, Eclipse construirá el proyecto Maven y podremos ver el proceso en la esquina inferior izquierda. 

## Actualizar dependencias en un proyecto Maven con Eclipse. 

Si actualizamos alguna versión en el POM, necesitaremos forzar a Eclipse a que se la descargue para poder trabajar con la versión que hemos añadido. Para ello tenemos que presionar las siguientes teclas: *Alt + F5* (si tienes configurado que las teclas F* se activen con Fn seguramente también tengas que pulsar esa tecla). 

Cuando pulsamos el atajo de teclas veremos aparecer una pantalla donde nos aparecerá el proyecto a actualizar (si tenemos más de uno, nos saldrá una lista donde podremos seleccionar el proyecto que queremos actualizar). 

Una vez seleccionado el proyecto, tenemos que marcar la opción *Force Update of Snapshots/Releases* y hacemos click en Ok. Esto descargará todas las nuevas dependencias y podremos trabajar en Eclipse con las versiones definidas en el POM. 

_Nota:_ También podemos acceder a esta opción haciendo click encima del proyecto con el botón derecho ->  Maven > Update Project...

## Cambiar la versión de Java de un proyecto importado por la del sistema. 

Cuando importamos un proyecto de Maven, lo más seguro es que aparezca con una versión de Java por defecto. Normalmente se suele definir en el POM (y deberíamos asegurarnos mantener exactamente esa) pero hay veces que en la importación aparece una versión errónea de Java y queremos forzar a que el proyecto use la versión que tenemos definida en nuestro sistema. Para cambiar esto tenemos que seguir los siguientes pasos: 

- Hacemos click con el botón derecho en el proyecto. 
- Seleccionamos Configure build Path -> Add Library
- En las librerías buscamos la JRE y añadimos la del sistema actual. 
- Una vez seleccionado hacemos click en aceptar y se aplicarán los cambios. 

Cuando los cambios estén guardados, en el proyecto se mostrará la versión correcta de Java que será aquella que tenemos instalada en nuestro sistema. 