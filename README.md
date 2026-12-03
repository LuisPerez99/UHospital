# UHospital — sistema de gestión hospitalaria

Aplicación full-stack para la administración de un hospital: registro y autenticación de
usuarios con roles, agenda de citas, historial médico y administración de pacientes y
médicos.

**Backend:** Go + Gin + MySQL · **Frontend:** React + TypeScript + Vite + Tailwind

## Stack

| Capa | Tecnología |
| --- | --- |
| Backend | Go 1.25, Gin, JWT (`golang-jwt/v5`), bcrypt |
| Base de datos | MySQL 8 |
| Frontend | React 19, TypeScript, Vite, Tailwind CSS, React Router |
| Infraestructura | Docker, Docker Compose, GitHub Actions |
| Pruebas | `go test`, `httptest` |

## Arquitectura

```
┌──────────────────────────┐
│  React + Vite + Tailwind │
│  (SPA, :5173 en dev)     │
└────────────┬─────────────┘
             │ HTTP + JWT (Bearer)
┌────────────▼─────────────┐
│      Gin API (:8080)     │
│  middleware JWT · CORS   │
│  users · auth · db       │
└────────────┬─────────────┘
             │ database/sql
┌────────────▼─────────────┐
│         MySQL 8          │
│  usuarios · paciente     │
│  doctor · administrador  │
└──────────────────────────┘
```

## Roles

| Rol | Acceso |
| --- | --- |
| `administrador` | Gestión completa: usuarios, médicos, pacientes |
| `doctor` | Consulta de pacientes, historial y citas |
| `paciente` | Perfil propio, historial y citas |

El rol viaja dentro del JWT (`role`) y se valida en el middleware de autorización.

## Endpoints

| Método | Ruta | Descripción |
| --- | --- | --- |
| POST | `/users/login` | Autentica y devuelve el JWT con el rol |
| POST | `/users/register/admin` | Registra usuario + ficha de administrador |
| POST | `/users/register/doctor` | Registra usuario + ficha de doctor |
| POST | `/users/register/paciente` | Registra usuario + ficha de paciente |
| GET | `/health` | Estado del servicio |

Ejemplo de login:

```bash
curl -X POST http://localhost:8080/users/login \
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

Documentación completa en [`docs/api.md`](docs/api.md).

## Puesta en marcha con Docker

```bash
cd backend
cp .env.example .env      # ajusta las credenciales
docker compose up --build
```

La base de datos se inicializa sola con `src/db/backup_uhospital.sql`.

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
# Backend
cd backend
go mod download
go run ./src

# Frontend
cd frontend
npm install
npm run dev        # http://localhost:5173
```

## Pruebas

```bash
cd backend
go test ./...
```

El flujo de CI (`.github/workflows/go.yml`) compila el proyecto en cada push a `main`.

## Estructura

```
.
├── backend/
│   ├── src/
│   │   ├── main.go          # arranque, CORS, conexión a MySQL
│   │   ├── db/              # conexión y script de inicialización
│   │   ├── middleware/      # validación de JWT
│   │   ├── users/           # modelos, servicios, controladores y rutas
│   │   └── utilities/       # hash de contraseñas y JWT
│   ├── Dockerfile
│   └── docker-compose.yml
├── frontend/
│   └── src/
│       ├── components/      # formularios, modales, tablas
│       ├── pages/           # dashboards por rol
│       ├── contexts/        # autenticación y configuración
│       └── models/          # tipos compartidos
└── docs/                    # documentación de la API
```

## Estado del proyecto

- Autenticación, registro por rol y control de acceso: **completos**.
- Administración de usuarios: **completa**.
- Vistas de citas e historial médico: **en desarrollo** (algunas usan datos de ejemplo).

## Autor

**Luis Pedro Pérez Monzón**
Universidad de San Carlos de Guatemala
