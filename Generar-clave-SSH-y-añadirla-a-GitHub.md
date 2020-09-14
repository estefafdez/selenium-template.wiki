Cómo generar una clave SSH y añadirla a GitHub. 

## Paso 1: Generar una clave SSH

En el caso de no disponer de una clave pública SSH deberá generarse. Las claves SSH se guardan en la carpeta ~/.ssh. Para comprobar si el usuario tiene ya una clave, a través de la consola de PowerShell hay que situarse en la carpeta y ver el contenido:

```
$ cd ~/.ssh

$ ls
```

## Paso 2: Añadir la clave a GitHub 

En [GitHub](https://github.com) se elige la opción "Settings" del menú de usuario y en los ajustes personales pulsamos en "SSH and GPG keys". 
