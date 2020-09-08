* Nota: este tutorial está pensando para el sistema operativo Windows. 

El JDK (Java Development Kit) es un subconjunto de lo que se define como un kit de desarrollo de software (SDK) en términos generales.

## Paso 1: Descargar el SDK

Podemos descargar el SDK desde la siguiente [URL](https://www.oracle.com/java/technologies/javase-downloads.html)

## Paso 2: Instalar el SDK

Instalamos el SDK ejecutando el .exe que nos hemos descargado. Una vez instalado tenemos que ver la ruta donde lo hemos instalado (en este caso en: C:\Program Files\Java), ya que la tendremos que definir después en las variables del sistema. 

## Paso 3: Definir el JAVA_HOME en las variables del sistema 

Abrimos las variables del sistema ("Editar las variables del sistema" > Opciones avanzadas > "Variables de entorno") y se añade una "Variable del sistema" con el botón "Nueva":

`JAVA_HOME = "RUTA A LA CARPETA DONDE HEMOS INSTALADO JAVA"`

En este caso el nombre de la variable es "JAVA_HOME" y la ruta es "C:\Program Files\Java\jdk-14.0.2"

Añadimos una nueva entrada en el PATH con JAVA_HOME y el directorio /bin. Para ello seleccionamos la variable del sistema "Path", pulsamos en "Editar" y añadimos con "Nuevo":

`PATH = ${JAVA_HOME}/bin`

En este caso se añadiría como: C:\Program Files\Java\jdk-14.0.2\bin


## Paso 4: Comprobamos que tenemos Java instalado correctamente viendo la versión

Abrimos el Powershell o terminal CMD y escribimos el siguiente comando:

`java -version`

Con esto nos aparecerá un mensaje mostrándonos la versión concreta instalada de Java en nuestro equipo y sabremos si las variables se han definido bien:

`java version "14.0.2" 2020-07-14
Java(TM) SE Runtime Environment (build 14.0.2+12-46)
Java HotSpot(TM) 64-Bit Server VM (build 14.0.2+12-46, mixed mode, sharing)`