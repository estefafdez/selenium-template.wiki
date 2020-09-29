## Añadir perfil de PowerShell de git

Para usar Git en PowerShell tendremos que instalar el paquete "posh-git":

```
Set-ExecutionPolicy -Scope LocalMachine -ExecutionPolicy RemoteSigned -Force
Install-Module posh-git -Scope CurrentUser -Force
Install-Module PowerShellGet -Force
Import-Module posh-git
Add-PoshGitToProfile -AllHosts
Import-Module <path-to-uncompress-folder>\src\posh-git.psd1
```

## Poner la ruta de la carpeta de git en el PATH de Windows

Igual que JAVA_HOME Y M2_HOME, tenemos que añadir GIT al path de Windows para que Powershell sepa dónde puede encontrarlo y reconozca los comandos. 

## Cómo ir rápido a una carpeta desde el command line. 

Una forma rápida de ir a una carpeta desde la consola es la siguiente:

- Abrimos la consola y escribimos el comando `cd`
- Abrimos el explorador de archivos y buscamos la carpeta a la que queremos ir. 
- Arrastramos esa carpeta a la consola y la ruta se añadirá después de ese comando `cd`que hemos escrito. 
- Hacemos click en enter y eso nos llevará a la carpeta que queremos. 

## Portapapeles en Windows. 

Una buena práctica para tener siempre a mano las últimas cosas que hemos copiadoy jugar con ellas es el portapapeles. 

En Mac por ejemplo tenemos que instalar programas externos para poder hacer uso de un portapapeles extendido. Windows 10 sí que trae un portapapeles por defecto y podemos activarlo de forma fácil de la siguiente manera:

- Nos vamos a **Configuración -> Sistema -> Portapapeles.**
- Activamos el **historial de portapapeles**. 
- Copiamos varias cosas (Windows es capaz de copiar elementos de hasta 4 MB de texto, html e imágenes).
- Hacemos **CTRL + V** y veremos la lista de cosas copiadas donde podremos seleccionar la que queremos pegar de las últimas que tenemos almacenadas en el portapapeles.

_Nota:_ Más info aquí: https://gerardoverduzco.com/2019/09/windows-10-recuerda-el-historial-del-portapapeles/



