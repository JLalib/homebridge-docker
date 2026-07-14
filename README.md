# 🏠 Homebridge y Docker: Convierte Todos tus Dispositivos en Accesorios Apple HomeKit y muchos más

[![GitHub](https://img.shields.io/badge/GitHub-Repositorio-blue)](https://github.com/JLalib/homebridge-docker)
[![Docker](https://img.shields.io/badge/Docker-Imagen-blue)](https://hub.docker.com/r/homebridge/homebridge)
[![License](https://img.shields.io/badge/Licencia-MIT-green)](https://github.com/JLalib/homebridge-docker/blob/main/LICENSE)

## 📋 Descripción general

Homebridge es un servidor ligero de código abierto que actúa como un puente entre el ecosistema de Apple HomeKit y dispositivos de terceros (como luces Xiaomi, cámaras Ring o termostatos Nest) que normalmente no serían compatibles. Una vez configurado, Homebridge simula ser un accesorio HomeKit, permitiendo que todos tus dispositivos aparezcan en la app Casa de Apple y puedan ser controlados con Siri.

La instalación con Docker simplifica enormemente el proceso, eliminando la necesidad de configurar manual de configurar dependencias y dependencias, proporcionando una aislado y estable.

## ✨ Características principales

- **Puente a HomeKit**: Convierte dispositivos incompatibles en accesorios HomeKit compatibles
- **Interfaz Web (UI)**: Incluye una interfaz de usuario fantástica para gestionar plugins, ver logs y realizar mantenimiento desde el navegador
- **Instalación Rápida**: La imagen de Docker ya incluye todas las dependencias necesarias
- **Aislamiento y Estabilidad**: El contenedor aísla Homebridge del resto de tu sistema operativo, evitando conflictos
- **Actualizaciones Fáciles**: Actualizaciones simples mediante `docker pull` y `docker compose up -d`
- **Soporte Multiplataforma**: Funciona en cualquier sistema que ejecute Docker
- **Control por Siri**: Controla todos tus dispositivos mediante comandos de voz a Siri

## 📋 Requisitos del sistema

- Docker y Docker Compose instalados
- Puerto 8581 disponible (para acceder a la interfaz web)
- Espacio de almacenamiento para la configuración de Homebridge (plugins, accesorios, etc.)
- Navegador web moderno para acceder a la interfaz de administración
- Dispositivos de terceros que deseas integrar con HomeKit (luces, cámaras, termostatos, etc.)

## 🐳 Instalación

### Docker Compose (Método recomendado)

Crea un archivo `docker-compose.yml` con el siguiente contenido:

```yaml
version: '3.8'
services:
  homebridge:
    image: homebridge/homebridge:latest
    container_name: homebridge
    restart: unless-stopped
    ports:
      - "8581:8581"
    volumes:
      - ./homebridge:/homebridge
      - /etc/localtime:/etc/localtime:ro
    environment:
      - TZ=Europe/Madrid
      - PGID=1000
      - PUID=1000
```

Luego, inicia el servicio:

```bash
docker compose up -d
```

Espera a que el contenedor se inicialice y luego abre tu navegador en `http://tu-servidor:8581` para acceder a la interfaz de Homebridge UI.

## ⚙️ Configuración

Homebridge se configura principalmente a través de su interfaz web accesible en `http://tu-servidor:8581`. Algunos aspectos importantes de configuración:

- **Volumen de configuración**: Los datos de configuración, plugins y accesorios se almacenan en el directorio `./homebridge` (mapeado a `/homebridge` dentro del contenedor)
- **Zona horaria**: Ajusta la variable `TZ` según tu zona horaria (por ejemplo, `America/New_York`, `Asia/Tokyo`)
- **UID/GID**: Los valores `PUID` y `PGID` deben coincidir con tu usuario del sistema para evitar problemas de permisos en el volumen montado
- **Acceso a dispositivos**: Para acceder a ciertos dispositivos (como sensores GPIO en Raspberry Pi), puede ser necesario agregar privilegios adicionales o montar dispositivos específicos

## 🚀 Primeros pasos

1. Asegúrate de tener Docker y Docker Compose instalados en tu sistema
2. Crea un directorio para el proyecto y coloca allí el archivo `docker-compose.yml`
3. Ejecuta `docker compose up -d` para iniciar el contenedor
4. Espera a que el contenedor se inicialice completamente (puede tomar un minuto la primera vez)
5. Abre tu navegador y navega a `http://localhost:8581` (o la IP de tu servidor y puerto configurado)
6. En la interfaz de Homebridge UI:
   - Configura tu nombre de usuario y contraseña de administrador
   - Instala los plugins necesarios para tus dispositivos (por ejemplo: `homebridge-xiaomi`, `homebridge-ring`, `homebridge-nest`, etc.)
   - Configura cada plugin según las instrucciones específicas
   - Guarda la configuración y reinicia Homebridge si es necesario
7. En la interfaz, verás un código QR que debes escanear con la app Casa de tu iPhone/iPad
8. ¡Disfruta de controlar todos tus dispositivos mediante Siri y la app Casa!

## 💡 Casos de uso

- **Integración de luces inteligentes**: Conecta luces Xiaomi, LIFX, TP-Link Kasa y muchas más a HomeKit
- **Cámaras de seguridad**: Integra cámaras Ring, Arlo, Reolink y otros sistemas no compatibles nativamente
- **Termostatos y climatización**: Controla termostatos Nest, Ecobee, Honeywell y otros desde la app Casa
- **Puertas y cerraduras inteligentes**: Integra cerraduras August, Yale, Schlage y similares
- **Sensores y detectores**: Añade sensores de movimiento, apertura, humo, agua y calidad del aire
- **Electrodomésticos**: Controla televisores, receptores AV, ventiladores y otros dispositivos mediante plugins
- **Sistemas de riego**: Integrar controladores de riego como Rachio o Orbit
- **Estaciones meteorológicas**: Mostrar datos de estaciones meteorológicas personales en la app Casa

## 🔒 Acceso remoto seguro (opcional)

Si deseas acceder a Homebridge desde fuera de tu red local de forma segura, puedes usar un proxy inverso como Caddy o Nginx para obtener un certificado gratuito de Let's Encrypt.

### Configuración Caddyfile (ejemplo)
```caddy
homebridge.tudominio.com {
    reverse_proxy localhost:8581
    encode gzip
}
```

> **⚠️ Importante**: Asegúrate de que tu instancia de Homebridge no esté expuesta directamente a internet sin autenticación. Aunque la interfaz de Homebridge incluye autenticación, usar un proxy inverso con SSL/TLS es altamente recomendado para acceso remoto.

### Acceso remoto seguro
1. Configura un dominio y apúntalo a la IP de tu servidor
2. Instala y configura Caddy o Nginx con el bloque de configuración mostrado arriba
3. Obtén automáticamente un certificado SSL de Let's Encrypt (Caddy lo hace automáticamente)
4. Accede a `https://homebridge.tudominio.com` de forma segura desde cualquier ubicación
5. Mantén tu sistema actualizado y revisa los logs periódicamente para detectar accesos no autorizados

## 🛠️ Gestión y mantenimiento

### Ver registros
```bash
docker compose logs -f
```

### Actualizar a la última versión
```bash
docker compose pull
docker compose up -d
```

### Reiniciar servicios
```bash
docker compose restart
```

### Ver estado de salud
```bash
docker compose ps
```

### Limpiar y comenzar desde cero
```bash
docker compose down -v  # Elimina contenedores, redes y volúmenes
# Luego elimina manualmente el directorio ./homebridge si deseas comenzar completamente limpio
```

## 📝 Licencia

Este proyecto se basa en el proyecto oficial [Homebridge](https://github.com/homebridge/homebridge) que está licenciado bajo la [Apache License 2.0](https://github.com/homebridge/homebridge/blob/master/LICENSE). La configuración y documentación proporcionada aquí está bajo la [MIT License](https://github.com/JLalib/homebridge-docker/blob/main/LICENSE).

---

> ✨ **Nota**: Este repositorio contiene la configuración Docker y documentación extraída del tutorial de Genbyte: [Homebridge y Docker: Convierte Todos tus Dispositivos en Accesorios Apple HomeKit y muchos más](https://genbyte.blogspot.com/2025/10/homebridge-y-docker-convierte-todos-tus.html)