# Skills — Gestor de Inventario 🍓🍕

Dos skills (guías reproducibles) para construir el proyecto **Gestor de
Inventario** y, en general, cualquier app con el mismo contrato front/back.

Cada skill es una carpeta con un `SKILL.md` (guía + reglas) y una carpeta
`references/` con código canónico listo para copiar.

## Skills incluidas

### [`gestor-inventario-front/`](gestor-inventario-front/)
Frontend del panel de inventario (tema pastel fresa).
**React 19 + Vite + TypeScript strict + React Router v7 + TanStack Query +
Zustand + Tailwind v4 (pnpm)**, conectado a una API con envelope
`{ ok, datos, error }` y JWT Bearer.
- `references/diseno.md` — sistema de diseño (`@theme`, componentes, Panel).
- `references/plantillas.md` — código canónico (cliente API, auth, hooks…).

### [`backend-fastapi-seguro/`](backend-fastapi-seguro/)
Backend **seguro y reutilizable** para cualquier proyecto nuevo.
**FastAPI + PostgreSQL 16 + SQLAlchemy 2.0 + Pydantic v2**, autenticación
**JWT** (HS256) con **bcrypt**, rate limiting anti fuerza bruta,
anti-enumeración de usuarios, fail-fast de secretos en producción, CORS
restringido, cabeceras de seguridad, contenedor Docker **sin root** y Swagger
documentado. Toda respuesta en el envelope `{ ok, datos, error }`.
- `references/plantillas.md` — núcleo de seguridad + CRUD genérico para copiar.

## El contrato compartido

Ambas mitades acuerdan dos cosas:

1. **Envelope** en toda respuesta: `{ ok, datos, error }`.
2. **JWT Bearer** en toda ruta de negocio (`Authorization: Bearer <token>`);
   públicas solo `POST /auth/login` y `GET /salud`.

## Cómo usarlas

Copia la carpeta de la skill donde tu herramienta las cargue (por ejemplo
`~/.claude/skills/`) o úsala como referencia directa: abre el `SKILL.md`, sigue
el flujo de creación y copia desde `references/` adaptando solo el dominio.
