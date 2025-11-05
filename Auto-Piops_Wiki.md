# AutoPiops - Configuración de Jenkins

Esta documentación describe la configuración completa de Jenkins para el servicio AutoPiops, incluyendo la integración con GitHub y la configuración de pipelines de organización.

## Tabla de Contenidos
1. [Requisitos Previos](#requisitos-previos)
2. [Configuración de GitHub Token](#configuración-de-github-token)
3. [Configuración de Credenciales en Jenkins](#configuración-de-credenciales-en-jenkins)
4. [Configuración de Pipeline de Organización](#configuración-de-pipeline-de-organización)
5. [Estructura del Repositorio Shared Library](#estructura-del-repositorio-shared-library)
6. [Configuración de Repositorios](#configuración-de-repositorios)

## Requisitos Previos

Para la configuración adecuada de Jenkins para el uso de AutoPiops necesitarás:

- **Jenkins instalado** y funcionando
- **Plugins de GitHub** instalados:
  - [Groovy Pipelines](https://plugins.jenkins.io/workflow-cps/)
  - [Git Client](https://plugins.jenkins.io/git-client/)
  - [GitHub](https://plugins.jenkins.io/github/)
- **Token de acceso** para GitHub con los permisos adecuados
- **Cuenta de GitHub** con acceso a los repositorios de la organización

## Configuración de GitHub Token

### Paso 1: Acceder a la configuración de GitHub

1. Ingresa a tu cuenta de [GitHub](https://github.com/)
2. Haz clic en tu foto de perfil (esquina superior derecha)
3. Selecciona **Settings** del menú desplegable

![Menú de configuración de GitHub](https://github.com/user-attachments/assets/f0b8964c-9686-4419-9c11-7e84285aa529)

### Paso 2: Acceder a Developer Settings

1. En el menú de configuración, desplázate hasta la parte inferior
2. Haz clic en **Developer settings**
3. En el nuevo menú, selecciona **Personal access tokens** > **Tokens (classic)**

![Developer Settings](https://github.com/user-attachments/assets/392e61d0-d10f-419f-89e0-ba2e29191640)

### Paso 3: Generar el Token

1. Haz clic en **Generate new token** > **Generate new token (classic)**
2. Asigna un nombre descriptivo al token (ej: "Jenkins AutoPiops")
3. Selecciona los **permisos mínimos necesarios**:
   - **repo** (si los repositorios son privados)
   - **notifications** (para enviar notificaciones)
   - **read:project** (para leer proyectos)
4. Haz clic en **Generate token**

> ⚠️ **Importante**: Guarda el token inmediatamente. No se volverá a mostrar una vez que salgas de la página.

![Personal Access Token](https://github.com/user-attachments/assets/a1cd063d-13ed-4523-bfc6-6e2b2b70a6e8)

## Configuración de Credenciales en Jenkins

### Paso 1: Acceder a las credenciales globales

1. Ve a la página principal de Jenkins
2. Haz clic en **Administrar Jenkins** (Manage Jenkins)
3. Selecciona **Credentials** del menú de administración
4. Haz clic en **global** dentro del dominio de credenciales
5. Selecciona **Add Credentials**

![Credenciales Globales](https://github.com/user-attachments/assets/6aba85bc-f2c4-46f2-879d-19418fca91b5)

### Paso 2: Configurar la credencial

1. Selecciona el tipo **Username with password**
2. Completa los campos:
   - **Username**: Tu nombre de usuario de GitHub
   - **Password**: El token generado en el paso anterior
   - **ID**: Un identificador único (ej: "github-autopiops-token")
   - **Description**: Una descripción clara (ej: "Token GitHub para AutoPiops")
3. Haz clic en **Create**

## Configuración de Pipeline de Organización

### Paso 1: Crear Organization Folder

1. Ve a la página principal de Jenkins
2. Haz clic en **Nueva tarea** (New Item)
3. Selecciona **Organization Folder**
4. Asigna un nombre descriptivo al proyecto
5. Haz clic en **OK**

### Paso 2: Configurar GitHub Organization

1. En la configuración del proyecto, completa:
   - **Display Name**: Nombre visible del proyecto
   - **Projects**: Selecciona **GitHub Organization**
2. Configura los parámetros de GitHub:
   - **Credentials**: Selecciona las credenciales creadas anteriormente
   - **Owner**: Nombre de la organización en GitHub
   
> 💡 **Nota**: No es necesario configurar la API manualmente, se establece automáticamente al guardar.

![Configuración GitHub Organization](https://github.com/user-attachments/assets/067dac4c-0439-43a0-ac17-5e71c42ef590)

### Paso 3: Configurar ubicación del Jenkinsfile

Es importante especificar la ubicación del `Jenkinsfile` en los repositorios de la organización (por defecto busca en la raíz del repositorio).

### Paso 4: Configurar Shared Library (Opcional)

Si utilizas una Shared Library, configura:
- **Name**: Nombre de la biblioteca compartida
- **Default version**: Versión por defecto (ej: "main" o "master")
- **Retrieval method**: Selecciona "Modern SCM"
- **Source Code Management**: Configura con las mismas credenciales
- **Repository HTTPS URL**: URL del repositorio de la Shared Library
- **Library Path**: Ruta dentro del repositorio (por defecto: raíz)

![Configuración Shared Library](https://github.com/user-attachments/assets/d966704d-579b-4b7b-a951-f8aa101800d4)

### Paso 5: Finalización

Una vez guardada la configuración, Jenkins comenzará automáticamente a escanear los repositorios de la organización en busca de `Jenkinsfile`.

![Escaneado de repositorios](https://github.com/user-attachments/assets/e9237334-d313-4203-a7bc-6d10e83a1461)

## Estructura del Repositorio Shared Library

La estructura de carpetas recomendada para el repositorio Shared Library es la siguiente:

```
shared-library/
├── vars/                    # Configuración de las shared libraries
├── resources/               # Almacenamiento de archivos .properties
├── assets/                  # Ficheros de apoyo que no son .groovy
├── src/
│   └── com/
│       └── jenkins/
│           ├── dao/         # Configuración para la conexión a la BBDD
│           └── utils/       # Archivos .groovy reutilizables
├── test/                    # Pruebas de la pipeline
└── scripts/                 # Desarrollos no hechos en groovy
```

### Descripción de carpetas:
- **`vars/`**: Contiene las funciones globales de la pipeline
- **`resources/`**: Archivos de configuración y propiedades
- **`assets/`**: Archivos de apoyo (documentación, scripts de shell, etc.)
- **`src/com/jenkins/dao/`**: Clases para conexión a bases de datos
- **`src/com/jenkins/utils/`**: Utilidades reutilizables en Groovy
- **`test/`**: Tests unitarios de la pipeline
- **`scripts/`**: Scripts en otros lenguajes (bash, python, etc.)

## Configuración de Repositorios

### Estructura requerida

Para integrar DevOps correctamente, cada repositorio debe incluir una carpeta llamada `config/` con tres archivos esenciales:

```
proyecto/
├── config/
│   ├── Jenkinsfile          # Configuración de Jenkins
│   ├── Dockerfile           # Configuración de Docker
│   └── .ci.config.yml       # Parámetros del repositorio
└── ... (resto del código)
```

> ⚠️ **Importante**: Estos tres archivos son imprescindibles para el correcto funcionamiento de la pipeline.

### Plantillas de archivos


#### Jenkinsfile
```groovy
@Library('SharedLibrary@') _

Builder()
```

#### Dockerfile
```dockerfile
FROM alpine:latest

RUN apk add --no-cache python3 py3-pip

WORKDIR /app

COPY . .

CMD ["python3", "app.py"]
```

#### .ci.config.yml
```yaml
version: "1.0"

ci:
  pipeline:
    name: "Pipeline CI/CD"
    stages:
      - checkout
      - build
      - test
      - deploy

  environment:
    name: "development"
    docker_image: "node:latest"
    variables:
      APP_ENV: "dev"
      DATABASE_URL: "postgres://user:password@db:5432/app"

  notifications:
    enabled: true
    slack_channel: "#devops-alerts"
    email: "team@example.com"

deploy:
  strategy: "blue-green"
  server: "production-server"
  restart_policy: "always"
```

### Descripción de archivos:

- **`Jenkinsfile`**: Define la pipeline de CI/CD que se ejecutará en Jenkins
- **`Dockerfile`**: Especifica cómo construir la imagen Docker del proyecto
- **`.ci.config.yml`**: Contiene la configuración específica del proyecto para la pipeline

---

## Conclusión

Una vez completados todos estos pasos, tendrás:
- ✅ Token de GitHub configurado
- ✅ Credenciales en Jenkins configuradas
- ✅ Pipeline de organización funcionando
- ✅ Repositorios preparados con los archivos necesarios
- ✅ Shared Library configurada (opcional)

Jenkins escaneará automáticamente los repositorios de tu organización y ejecutará las pipelines definidas en cada `Jenkinsfile`.