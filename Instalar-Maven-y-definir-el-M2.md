## Paso 1: Descargar Apache Maven
Podemos descargar el zip (apache-maven-3.6.3-bin.zip) de la [web oficial de Maven](http://maven.apache.org/download.cgi)

Se descomprime en una carpeta "Maven" que se ha creado en C:\

## Paso 2: Añadir MAVEN_HOME en las variables del sistema

Abrimos las variables del sistema ("Editar las variables del sistema" > Opciones avanzadas > "Variables de entorno") y en "Variables del sistema" se añade con "Nueva":

`MAVEN_HOME = C:\Maven\apache-maven-3.6.3`

En las variables del sistema seleccionamos "Path", pulsamos el botón "Editar" y haciendo click en "Nuevo" la añadimos.

`%MAVEN_HOME%\bin`

## Paso 3: Comprobamos la versión de Maven

Abrimos el Powershell o terminal CMD y escribimos el siguiente comando:

`mvn -version`

Y obtenemos el mensaje que indica la versión, por lo que la variable se ha definido correctamente:

`Maven home: C:\Maven\apache-maven-3.6.3\bin\..
Java version: 14.0.2, vendor: Oracle Corporation, runtime: C:\Program Files\Java\jdk-14.0.2
Default locale: es_ES, platform encoding: Cp1252
OS name: "windows 10", version: "10.0", arch: "amd64", family: "windows"`


