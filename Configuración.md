# Configuración Jenkins
Documentación para la configuración de Jenkins para el servicio de AutoPiops.

## Requisitos
Para la configuración adecuada de Jenkis para el uso de AutoPiops es de:

Tener Jenkins instalado
Tener los siguientes Plugins de Github:
[Groovy Pipelines](https://plugins.jenkins.io/workflow-cps/)
[Git Client](https://plugins.jenkins.io/git-client/)
[GitHub](https://plugins.jenkins.io/github/)
Generar un token de acceso para GitHub, en una cuenta con permisos adecuados.

## Pasos
A continuación se detallarán los pasos a seguir para la correcta configuración de Jenkins.

Token de GitHub
Para este paso deberemos ingresar en nuestra cuenta de [GitHub](https://github.com/). Al clicar en nuestra foto de perfil nos aparecerá otro menú. Deberemos clicar en settings.
![Imagen](vscode-remote://wsl%2Bubuntu/home/atrodriguez/mi/auto-piops.wiki/Configuraci%C3%B3n_Setting.png)

En el siguiente menú nos vamos hasta abajo, deberemos clicar en Developer settings.

Nuevamente se nos abrirá otro menú, clicaremos en Personal acces tokens > tokens (classic).

Generaremos un token para jenkins con los permisos necesarios. Los permisos mínimos son: 
Repo (si los repositorios son privados)
Notifications (en el caso de querer notificar)
read:Project

Deberemos guardar el token. No se volverá a mostrar!


Credenciales - Jenkins