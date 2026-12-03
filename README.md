# UHospital — backend

API REST en **Go** para la gestión de un hospital: registro y autenticación de usuarios con
roles, pacientes, médicos y administradores.

> **Estado:** API completa y probada en local. **Todavía no está desplegada**, así que el
> frontend de la rama `develop` sigue funcionando con datos de ejemplo. Este README cubre
> solo el backend; el del frontend está en
> [`develop`](https://github.com/LuisPerez99/UHospital/tree/develop).

## Stack

| Capa | Tecnología |
| --- | --- |
| Lenguaje | Go 1.25 |
| Framework HTTP | Gin |
| Base de datos | MySQL 8 (`database/sql`) |
| Autenticación | JWT (`golang-jwt/v5`) + bcrypt |
| Contenedores | Docker, Docker Compose |
| Pruebas | `go test`, `httptest` |

## Arquitectura

```
        HTTP + JSON
            │
┌───────────▼────────────┐
│      Gin API (:8080)   │
│  CORS · middleware JWT │
│  users · auth · db     │
└───────────┬────────────┘
            │ database/sql
┌───────────▼────────────┐
│        MySQL 8         │
│  usuarios · paciente   │
│  doctor · administrador│
└────────────────────────┘
```

## Autenticación y roles

- La contraseña se guarda con **bcrypt**; nunca se devuelve en las respuestas.
- El login emite un **JWT** firmado con `JWT_SECRET` que incluye `user_id`, `username`,
  `email` y `role`.
- El middleware `middleware/auth.go` valida el token y expone el rol al handler.
- Roles: `administrador` (gestión completa), `doctor` y `paciente`.

## Endpoints

Todas las rutas cuelgan de `/api/users`.

| Método | Ruta | Descripción |
| --- | --- | --- |
| POST | `/api/users/login` | Autentica y devuelve el JWT con el rol |
| POST | `/api/users/register/admin` | Registra usuario + ficha de administrador |
| POST | `/api/users/register/doctor` | Registra usuario + ficha de doctor |
| POST | `/api/users/register/paciente` | Registra usuario + ficha de paciente |
| GET | `/ping` | Health check simple |
| GET | `/` | Mensaje de bienvenida |

### Ejemplo de login

```bash
curl -X POST http://localhost:8080/api/users/login \
  -H "Content-Type: application/json" \
  -d '{"email":"admin@uhospital.com","password":"SecurePass123!"}'
```

```json
{
  "token": "<jwt>",
  "token_type": "Bearer",
  "expires_at": "2026-12-04T15:04:05Z",
  "role": "administrador"
}
```

### Ejemplo de registro

```bash
curl -X POST http://localhost:8080/api/users/register/paciente \
  -H "Content-Type: application/json" \
  -d '{
    "user": {
      "email": "maria.garcia@example.com",
      "password": "SecurePass123!",
      "username": "maria.garcia",
      "rol": "paciente"
    },
    "paciente": {
      "nombre": "María",
      "apellido": "García",
      "email": "maria.garcia@example.com",
      "fecha_nacimiento": "1992-08-15",
      "genero": "F",
      "telefono": "+502 5555-5555",
      "direccion": "Zona 10, Guatemala"
    }
  }'
```

Documentación completa en [`docs/api.md`](docs/api.md).

## Puesta en marcha con Docker

```bash
cd backend
cp .env.example .env      # ajusta las credenciales
docker compose up --build
```

El contenedor de MySQL inicializa el esquema desde `src/db/backup_uhospital.sql` y el
backend espera a que la base esté saludable antes de arrancar.

### Variables de entorno

| Variable | Descripción | Ejemplo |
| --- | --- | --- |
| `PORT` | Puerto del backend | `8080` |
| `ORIGIN_PORT` | Puerto del frontend permitido por CORS | `5173` |
| `HOSTNAME` | Host permitido por CORS | `localhost` |
| `DB_HOST` | Host de MySQL | `db` |
| `DB_PORT` | Puerto de MySQL | `3306` |
| `DB_USER` | Usuario de la base | `uhospital` |
| `DB_PASSWORD` | Contraseña de la base | `cambiar_en_produccion` |
| `DB_NAME` | Nombre de la base | `uhospital` |
| `JWT_SECRET` | Clave para firmar los tokens | cadena larga y aleatoria |

> `JWT_SECRET` es obligatorio en producción: si falta, el backend usa una clave de
> desarrollo (`dev-secret-key`).

## Desarrollo local

```bash
cd backend
go mod download
go run ./src
```

Requiere un MySQL accesible con el esquema de `src/db/backup_uhospital.sql`.

## Pruebas

```bash
cd backend
go test ./...
```

Hay pruebas de los servicios de usuario en `src/users/services_test.go` y `main_test.go`.

## Estructura

```
backend/
├── src/
│   ├── main.go          # arranque, CORS, conexión a MySQL
│   ├── db/              # conexión y script de inicialización
│   ├── middleware/      # validación de JWT
│   ├── users/           # modelos, servicios, controladores y rutas
│   └── utilities/       # hash de contraseñas y JWT
├── Dockerfile
├── docker-compose.yml
└── .env.example
```

## Despliegue pendiente

Para conectar el frontend hace falta publicar la API y la base de datos. Opciones
razonables para un proyecto de este tamaño:

- API en un servicio con contenedores (Render, Railway, Fly.io) y MySQL gestionado.
- Variables de entorno del proveedor en lugar del `.env`.
- Actualizar `VITE_BACKEND_HOST` en el frontend y habilitar CORS para el dominio de Vercel.

## Ramas

| Rama | Contenido |
| --- | --- |
| `main` | Frontend publicado en Vercel |
| `develop` | Desarrollo activo del frontend |
| `feature/backend` | Esta rama: API en Go + MySQL |

## Autor

**Luis Pedro Pérez Monzón**
Universidad de San Carlos de Guatemala
