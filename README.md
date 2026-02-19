# Immich — Self-Hosted Photo & Video Management

Instalación personal de [Immich](https://github.com/immich-app/immich) para gestión de fotos y videos con respaldo automático desde dispositivos móviles.

## Requisitos

- **Docker Engine 25+** con el plugin `docker compose`
- **RAM**: 6 GB mínimo (8 GB recomendado)
- **CPU**: 2 cores mínimo (4 recomendado)
- **Almacenamiento**: filesystem compatible con permisos Unix (EXT4, ZFS, APFS)

## Instalación rápida

```bash
# 1. Clonar este repositorio
git clone https://github.com/gonzalezulises/immich-app.git
cd immich-app

# 2. Crear el archivo .env a partir del ejemplo
cp .env.example .env

# 3. Generar una contraseña segura para la base de datos
openssl rand -hex 16
# Copiar el resultado en DB_PASSWORD dentro de .env

# 4. Ajustar timezone si no es America/Panama
# Editar TZ en .env — lista completa: https://en.wikipedia.org/wiki/List_of_tz_database_time_zones

# 5. Levantar los contenedores
docker compose up -d
```

## Acceso

- **Web**: http://localhost:2283
- **App móvil** (iOS/Android): usar `http://<IP_LOCAL>:2283` como punto de acceso (ambos dispositivos deben estar en la misma red WiFi)
- Para obtener la IP local del servidor:
  - **macOS**: `ipconfig getifaddr en0`
  - **Linux**: `hostname -I | awk '{print $1}'`

Al acceder por primera vez, se crea la cuenta de administrador.

## Contenedores

| Servicio | Descripción | Puerto |
|---|---|---|
| `immich_server` | Servidor principal (API + web) | 2283 |
| `immich_machine_learning` | Reconocimiento facial, búsqueda inteligente | interno |
| `immich_postgres` | Base de datos PostgreSQL con pgvector | 5432 (interno) |
| `immich_redis` | Cache (Valkey/Redis) | 6379 (interno) |

## Actualización

```bash
cd immich-app
docker compose pull
docker compose up -d
```

## Comandos útiles

```bash
# Ver estado de los contenedores
docker compose ps

# Ver logs en tiempo real
docker compose logs -f

# Detener todos los servicios
docker compose down

# Detener y eliminar datos (DESTRUCTIVO)
docker compose down -v
```

## Estructura de archivos

```
immich-app/
├── docker-compose.yml   # Definición de servicios (del release oficial)
├── .env                 # Variables de entorno (no versionado)
├── .env.example         # Plantilla de variables
├── library/             # Fotos y videos subidos (no versionado)
└── postgres/            # Datos de PostgreSQL (no versionado)
```

## Documentación oficial

- https://docs.immich.app/
- https://docs.immich.app/install/docker-compose
- https://docs.immich.app/install/environment-variables
