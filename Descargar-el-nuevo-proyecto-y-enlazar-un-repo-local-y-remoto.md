Una vez que tenemos una copia (fork) del proyecto en nuestro repositorio, hacemos un clonado para guardarlo en nuestro ordenador en local. Para obtener la dirección, en Github nos dirigimos al nuestro repositorio, pulsamos en el botón "Code", seleccionamos "SSH" y copiamos la dirección. En PowerShell ejecutamos:

`git clone git@github.com:isabelaliaga/selenium-template.git`

Ahora tu ORIGEN es tu FORK.

Para poder comenzar cualquier acción sobre el repositorio que nos acabamos de bajar tenemos que entrar en la carpeta del proyecto:

`cd nombreCarpeta`

En este caso: 
`cd .\selenium-template\`

Una vez que tenemos nuestro origen, añadimos el repositorio "estefafdez/selenium-template" como UPSTREAM.

`git remote add upstream git@github.com:estefafdez/selenium-template.git`

Actualizamos todo lo que tenemos desde upstream en nuestro repositorio local:

`git fetch upstream`

Ordenamos los commits desde upstream después de descargarlos:

`git pull --rebase upstream master`

Hacemos un push a nuestro master desde nuestro ORIGIN (local) para actualizar toda la información:

`git push origin master`

¿Cómo subo los cambios?

Cuando tenemos el proyecto descargado, comenzamos a trabajar con él de forma normal, y cuando queramos subir los cambios al repositorio haremos lo siguiente:

Nos traemos los cambios de upstream para ver si hay algo nuevo en el repositorio:

`git pull upstream master`

Una vez que tengamos todo actualizado y solo nos quede subir nuestros cambios, haremos:

```
git add -A
git status
git commit -m "Mensaje del commit"
git push origin master
git pull upstream master
```

Y con esto ya están subidos los cambios a nuestro repositorio origin.

Ahora nos vamos a nuestro repositorio origin y hacemos un new merge request.