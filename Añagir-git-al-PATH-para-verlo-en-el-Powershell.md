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



