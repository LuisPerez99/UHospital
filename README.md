# UHospital — frontend

**Demo:** [u-hospital.vercel.app](https://u-hospital.vercel.app/)

Aplicación web para la gestión de un hospital: inicio de sesión por roles, agenda de
citas, historial médico y administración de usuarios.

> **Estado:** SPA desplegada en Vercel y funcional, pero **todavía trabaja con datos de
> ejemplo en el cliente**. El backend existe y está completo en la rama
> [`feature/backend`](https://github.com/LuisPerez99/UHospital/tree/feature/backend), pero
> aún no hay un servicio en la nube donde desplegarlo, así que el frontend no consume la API.

## Stack

| Capa | Tecnología |
| --- | --- |
| UI | React 19, TypeScript, Tailwind CSS 4 |
| Build | Vite 7 |
| Ruteo | React Router 7 |
| Estado | Context API + `localStorage` |
| Iconos y avatares | `react-icons`, `boring-avatars` |
| Despliegue | Vercel |

## Pantallas

| Rol | Vistas |
| --- | --- |
| Público | Inicio, login, registro, recuperación de contraseña |
| Administrador | Gestión de usuarios (alta, edición, activación), perfil |
| Doctor | Agenda de citas, perfil |
| Paciente | Citas, historial médico, perfil |

Las rutas viven bajo `/dashboard/{admin,doctor,paciente}` y los dashboards se cargan con
`React.lazy` para reducir el bundle inicial.

## Cuentas de prueba

La demo no tiene backend, así que puedes entrar con cualquiera de estos usuarios de ejemplo:

| Rol | Correo | Contraseña |
| --- | --- | --- |
| Administrador | `admin@example.com` | `adminpassword` |
| Doctor | `doctor1@example.com` | `doctorpassword` |
| Paciente | `patient1@example.com` | `patientpassword` |

Están definidos en [`src/data/users.ts`](frontend/src/data/users.ts).

## Cómo funciona hoy

```
┌──────────────────────────────────────────────┐
│                React SPA (Vite)              │
│                                              │
│  AuthContext     sesión en localStorage      │
│  ConfigContext   baseURL desde variables env │
│  data/*.ts       usuarios y citas de ejemplo │
│  pages/          dashboards por rol          │
└──────────────────────────────────────────────┘
```

- El login valida el correo y la contraseña contra los arreglos de `src/data/users.ts`.
- La sesión se guarda en `localStorage` (`loggedInUser`) y se recupera al recargar.
- Los cambios de usuarios y citas viven en el estado de React: al refrescar se pierden.

## Ejecución local

```bash
cd frontend
pnpm install      # o npm install
pnpm dev          # http://localhost:5173
```

Compilar para producción:

```bash
pnpm build        # genera frontend/dist
pnpm preview
```

## Variables de entorno

| Variable | Por defecto | Uso |
| --- | --- | --- |
| `VITE_BACKEND_HOST` | `localhost` | Host de la API |
| `VITE_BACKEND_PORT` | `8080` | Puerto de la API |

`ConfigContext` ya construye la `baseURL` a partir de estas variables, pero **ninguna
llamada la consume todavía**. Cuando el backend esté desplegado, apunta `VITE_BACKEND_HOST`
a su dominio y activa las peticiones (hay ejemplos comentados en `NavBar.tsx`).

## Estructura

```
frontend/
├── src/
│   ├── components/     # formularios, modales, tablas, navbar, footer
│   ├── contexts/       # AuthContext (sesión) y ConfigContext (API)
│   ├── data/           # usuarios y citas de ejemplo
│   ├── models/         # tipos compartidos (User, Paciente, Doctor, Admin)
│   ├── pages/          # Login, Home, Register, ResetPassword, dashboards
│   └── utils/          # validaciones de formularios
├── index.html
└── vite.config.ts
```

## Ramas

| Rama | Contenido |
| --- | --- |
| `main` | Versión publicada en Vercel |
| `develop` | Desarrollo activo del frontend |
| `feature/backend` | API REST en Go + MySQL (aún sin desplegar) |

## Hoja de ruta

- [x] Autenticación y sesión en el cliente
- [x] Gestión de usuarios en memoria
- [x] Vistas por rol (administrador, doctor, paciente)
- [ ] Conectar el frontend con la API de `feature/backend`
- [ ] Persistencia real y validación en servidor
- [ ] Módulo de reportes
- [ ] Desplegar el backend y cerrar el ciclo

## Autor

**Luis Pedro Pérez Monzón**
Universidad de San Carlos de Guatemala
