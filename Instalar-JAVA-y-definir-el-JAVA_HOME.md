* Nota: este tutorial está pensando para el sistema operativo Windows. 

## Paso 1: Descargar el SDK. 

Podemos descargar el SDK desde la siguiente [URL](https://www.oracle.com/java/technologies/javase-downloads.html)

## Paso 2: Instalar el SDK

Instalamos el SDK ejecutando el .exe que nos hemos descargado. Una vez instalado tenemos que ver la ruta donde lo hemos instalado ya que la tendremos que definir después en las variables del sistema. 

## Paso 3: Definir el JAVA_HOME en las variables del sistema. 

Abrimos las variables del sistema (...) y añadimos dos valores:

`JAVA_HOME = "RUTA A LA CARPETA DONDE HEMOS INSTALADO JAVA"`

Añadimos una nueva entrada en el PATH con JAVA_HOME y el directorio /bin:

`PATH = ${JAVA_HOME}/bin`

## Paso 4: Comprobamos que tenemos Java instalado correctamente viendo la versión. 

Abrimos el Powershell o terminal CMD y escribimos en siguiente comando:

`java -version`

Con esto nos aparecerá un mensaje mostrándonos la versión concreta instalada de Java en nuestro equipo y sabremos si las variables se han definido bien:

`poner ejemplo de versión de java`