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

### Token de GitHub
Para este paso deberemos ingresar en nuestra cuenta de [GitHub](https://github.com/). Al clicar en nuestra foto de perfil nos aparecerá otro menú. Deberemos clicar en settings.

![Imagen](https://github.com/user-attachments/assets/f0b8964c-9686-4419-9c11-7e84285aa529)

En el siguiente menú nos vamos hasta abajo, deberemos clicar en Developer settings.

Nuevamente se nos abrirá otro menú, clicaremos en Personal acces tokens > tokens (classic).

![Developer Settings](https://github.com/user-attachments/assets/392e61d0-d10f-419f-89e0-ba2e29191640)

Generaremos un token para jenkins con los permisos necesarios. Los permisos mínimos son: 
Repo (si los repositorios son privados)
Notifications (en el caso de querer notificar)
read:Project

Deberemos guardar el token. No se volverá a mostrar!

![Personal_Acces_Token](https://github.com/user-attachments/assets/a1cd063d-13ed-4523-bfc6-6e2b2b70a6e8)


### Credenciales - Jenkins

Para insertar las credenciales en Jenkins, deberemos ir a la página principal de Jenkins y a Administrar Jenkins. Uno de los menús se llama "Credentials", accedemos a él, y clicaremos en "global". Pulsamos en añadir una credencial.

![Credenciales Globales](https://github.com/user-attachments/assets/6aba85bc-f2c4-46f2-879d-19418fca91b5)

Debemos elegir una credencial de tipo Username with password. Le indicamos el nombre de usuario y en password el token, y ya estaría creada la credencial.