Recomendación: curso básico gratuito de Git de Code School llamado [Try Git](https://www.pluralsight.com/courses/how-git-works)

## Configurar una cuenta de Git

Para poder configurar una cuenta, tenemos que realizar una configuración previa para poder realizar cualquier acción en git.

```
git config -global user.email "you@example.com"
git config -global user.name "Your Name"
```

__Nota: Si sólo queremos identificarnos en un repositorio concreto, podemos omitir el comando –global.__

## Iniciar un repositorio de Git

Para iniciar un repositorio de git usamos el comando:

``` 
git init
``` 

## Clonar un repositorio en nuestra máquina local.

Para poder descargarnos por primera vez un repositorio a nuestro ordenador desde github tenemos que realizar un clonado de éste. Para ello usamos el siguiente comando:

```
git clone URLRepositorio
```

Por ejemplo (por clonado con SSH):

```
git clone git@github.com:estefafdez/selenium-template.git
```

## Añadir un fichero

Para añadir un fichero a git debemos usar el comando:

```
git add example.txt
```

Tenemos varias categorías cuando vamos a añadirlo que debemos tener en cuenta:

    - **Staged:** ficheros listos para hacer el commit.
    - **Unstaged:** ficheros con cambios que no están preparados para hacer el commit.
    - **Untracked:** Ficheros que no están en Git, normalmente son ficheros nuevos o recién creados.
    - **Deleted:** Ficheros que han sido borrados del proyecto pero aún no lo han sido de Git.

Podemos añadir todos los cambios con el siguiente comando:

```
git add -A
```

Borrar ficheros de stagin area:

```
git reset <filename>
```

Con ese comando borramos todos los ficheros o el fichero específico que pasemos de la staging area.

## Hacer un commit en Git.

Lo primero que debemos hacer es un **git status** para que Git reconozca los cambios que hemos hecho y de los que vamos a hacer commit.

A continuación veremos los ficheros que están en la Stating Área pero aún no están en nuestro repositorio (master), podemos añadir o borrar los ficheros del staging area antes de almacenarlos en el repositorio.
Cuando tenemos preparados todos los ficheros de los que vamos a hacer commit, escribimos:

```
git commit -m "Comentario del commit".
```

El comando -m nos permite añadir un comentario a nuestro commit.

## Añadir varios ficheros del mismo tipo.

Si tenemos varios ficheros del mismo tipo (varios txt o .java que necesitemos añadir) podemos hacerlo mediante el comando siguiente con el *:

```
git add '*.txt'
```

Una vez que tenemos todos los ficheros añadidos en la staging area, tenemos que hacer un git commit para subir los cambios al repositorio (master):

```
git commit -m "Comentario del commit"
```

## Ver el histórico de Commits

Para ver el histórico de los commits que hemos hecho en el repositorio podemos usar el comando:

```
git log
```

y se nos mostrarán todos los cambios que hemos hecho en nuestro repositorio master. También podemos usar el comando:

```
git log -summary
```

para ver más información de cada commit.

## Crear un repositorio remoto

Cuando queramos crear un repositorio remoto donde almacenar nuestro proyecto (por ejemplo en GitHub) y queramos actualizarlo con nuestro repositorio en local, necesitamos usar el comando:

```
git remote add origin https://github.com/myrepo.git.
```

Esto añade nuestro repositorio local a la dirección que le indiquemos, en este caso, nuestro repositorio de GitHub cuyo nombre será origin (es el estándar que se suele dar).

## Hacer un push a un repositorio remoto

El comando push le dice a git dónde poner los commits cuando estén listos, en este caso vamos a hacer un push con todos los cambios que tenemos en local a nuestro repositorio origin en GitHub. El nombre de nuestro repositorio remoto es origin y nuestro branch local es master. El comando -u le dice a git que recuerde los parámetros necesarios para hacer el push, de esta forma la siguiente vez que queramos hacerlo sólo necesitemos hacer un git push. El comando para hacer nuestro primer push es:

```
git push -u origin master
```

## Hacer un pull a un repositorio remoto

Cuando tenemos a varias personas colaborando el mismo proyecto, debemos descargarnos sus cambios antes de hacer un push de nuestro código, para ello debemos comprobar los cambios en el repositorio con el comando:

```
git pull origin master.
```

Es importante tener en cuenta que hay veces que cuando hacemos un pull de todos los cambios disponibles, hay cambios que nos aparecen y de los que no queremos hacer commit aún. Una opción para seleccionar los cambios que aún no queremos subir (hacer commit) es hacer un stash a los cambios. Usando el comando:

```
git stash
```

podemos descartar los cambios realizados, y con el comando:

```
git stash apply
```

podemos volver a aplicar los cambios después del pull.

## Diferencias.

Si hemos tenido cambios en el repositorio y queremos ver qué es lo que ha cambiado, usamos el comando:

```
git diff
```

y se mostrará una lista de los cambios realizados. Si queremos ver cuál es la diferencia entre nuestro commit más reciente, podemos verlo usando el puntero al HEAD con el comando:

```
git diff HEAD
``` 

HEAD es un puntero que contiene tu posición con respecto a todos los commits que se han realizado. Por defecto HEAD te posiciona en tu commit más reciente, de esta forma podrás ver de forma sencilla la referencia a ese commit y los cambios realizados.

### Diferencias con Staged

Otro uso del comando diff es el poder ver todos los cambios realizados en ficheros que están en estado staged. Recordamos que staged es el estado de los ficheros que ya hemos dicho a git que están listos para hacer el commit. Para ver estas diferencias usamos el comando:

```
git digg -staged
```

### Reseteando el Staged

Podemos quitar ficheros del estado staged usando el comando git reset. Para hacer un reset de un fichero concreto usamos el comando:

```
git reset carpeta/fichero.txt
```

### Deshacer

Si después de hacer algún reset nos damos cuenta de que queremos deshacer algún cambio que hemos realizado (dejarlo como estaba antes de nuestro último commit), podemos usar el comando:

```
git checkout -- fichero.txt
```

## Crear una nueva rama

Para crear una nueva rama o copia del código usamos el comando:

```
git branch <branch>
```

Para ver todas las ramas (branch) que tenemos en el repositorio usamos:

```
git branch
```

Si queremos cambiar de un branch a otro lo hacemos mediante el comando:

```
git checkout <branch>
```

## Borrar un fichero o una carpeta

Para borrar un fichero concreto usamos el comando:

```
git rm 'fichero.txt'
```

Para borrar varios ficheros de un mismo tipo usamos:

```
git rm '*.txt'
```

Para borrar de forma recursiva un directorio con carpetas dentro usamos:

```
git rm -r directorio
```

__Nota__: Para aplicar los cambios después de borrar algún fichero siempre tenemos que hacer un commit con el comando:

```
git commit -m "Comentario del commit"
```

## Hacer un merge desde un branch a la rama master

Para ello nos vamos a la rama master con el comando:

```
git checkout master
```

Hacemos un merge en la rama master indicando con qué branch queremos hacer el merge:

```
git merge <branch>
```

Una vez completado el merge con la rama master, borramos nuestro branch con el comando:

```
git branch -d <branch>
```

y hacemos un push final para guardar todos los cambios:

```
git push
```

## Trabajar con ramas.

### Crear una rama y movernos a ella

Si tenemos varias ramas en un repositorio y queremos trabajar con ellas, debemos descargarnos las ramas después de realizar el clone del repositorio (como hemos visto anteriormente). Para ello usamos los siguientes comandos:

```
git clone URLRepositorio
git fetch origin
git checkout -b "nombreDeLaRama"
```

Al hacer -b creamos la rama en nuestro repositorio local.  El nombre de la rama debe estar entre comillas.

### Movernos a una rama concreta

Para movernos a una rama concreta tenemos que hacerlo mediante el siguiente comando:

```
git checkout nombreRama
```

En este caso, el nombre de la rama irá sin comillas.

### Subir los cambios

Una vez que hayamos trabajado con la rama que hemos bajado y queramos subir nuestros cambios hacemos los siguientes pasos:

- Comprobamos los ficheros que han cambiado:

```
git status
```

- Añadimos los ficheros que queremos subir.

```
git add "nombreFichero"
```

- También podemos añadir todos los ficheros que se han modificado.

```
git add -A
```

- Hacemos un commit en nuestra rama local.

```
git commit -m "mensajeParaElCommit"
```

- Subimos los cambios al repositorio.

```
git push origin nombreRama
```

### Actualizar desde una rama

Para traernos los cambios desde un repositorio a nuestra rama local debemos actualizarnos mediante el comando pull de la siguiente forma:

```
git pull origin nombreRama
```

Listar todas las ramas por autor ordenadas por fecha:

```
git for-each-ref --format='%(committerdate) %09 %(authorname) %09 %(refname)' | sort -k5n -k2M -k3n -k4n
```
