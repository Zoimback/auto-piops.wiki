# Usa una imagen ligera de Alpine
FROM alpine:latest  

# Instala Python y sus dependencias
RUN apk add --no-cache python3 py3-pip  

# Establece el directorio de trabajo
WORKDIR /app  

# Copia los archivos de la aplicación al contenedor
COPY . .  

# Ejecuta el script principal cuando el contenedor inicie
CMD ["python3", "app.py"]
