# Estructura de carpetas del repositorio

- `vars/` → Configuración de las shared libraries
- `resources/` → Almacenamiento de archivos `.properties`
- `assets/` → Ficheros de apoyo que no son `.groovy`
- `src/zom/jenkins/`
  - `dao/` → Configuración para la conexión a la BBDD
  - `utils/` → Archivos `.groovy` reutilizables para apoyo de las shared libraries
- `test/` → Pruebas de la pipeline
- `scripts` → Desarrollos no hechos en groovy