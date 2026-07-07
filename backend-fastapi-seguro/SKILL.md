---
name: backend-fastapi-seguro
description: Crea el backend seguro de CUALQUIER proyecto nuevo con FastAPI + PostgreSQL 16 + SQLAlchemy 2.0 + Pydantic v2. Núcleo reutilizable y endurecido en seguridad: autenticación JWT Bearer (HS256 con algoritmo fijado), contraseñas con bcrypt, protección contra fuerza bruta (rate limiting en login) y enumeración de usuarios, secretos por entorno con arranque que falla si son inseguros en producción, CORS restringido, cabeceras de seguridad, contenedor Docker sin root y TODA respuesta en el envelope {ok, datos, error} con Swagger documentado (botón Authorize). Usar SIEMPRE que el usuario pida crear el backend/API de un proyecto (inventario, TaskMaster o uno nuevo), montar el servidor desde cero, añadir login con token seguro, dockerizar con PostgreSQL, documentar en Swagger, o endurecer la seguridad de una API — aunque no nombre esta skill. Adaptar el dominio (modelos/routers) por proyecto; el núcleo de seguridad NO se toca.
---

# Backend seguro — FastAPI + PostgreSQL (reutilizable)

Propósito: montar el backend de **un proyecto nuevo cualquiera** con un núcleo
**seguro por defecto** que no cambia entre proyectos. Solo se adapta el dominio
(entidades y sus routers). El resto —auth, envelope, seguridad, Docker,
PostgreSQL, Swagger— se copia tal cual de `references/plantillas.md`.

Dos supuestos que el frontend da por hechos y que esta skill garantiza:

1. **Toda respuesta viaja en el envelope `{ ok, datos, error }`** (también los
   errores: validación, 401, 404, 500).
2. **Toda ruta de negocio exige `Authorization: Bearer <token>`.** Públicas
   solo: `POST /auth/login` y `GET /salud`. Un **401** cierra la sesión en el
   front.

> Para un proyecto nuevo: reemplaza el recurso de ejemplo (`Recurso`) por tus
> entidades. **No modifiques** `config.py`, `seguridad.py`, `envelope.py`, los
> manejadores de excepción ni la configuración de seguridad de `main.py`.

## Stack fijo (no sustituir piezas)

| Pieza | Elección | Por qué / trampa |
|---|---|---|
| Framework | **FastAPI** | Swagger/OpenAPI nativo; `openapi_url="/api/openapi.json"` |
| ORM | **SQLAlchemy 2.0** (`Mapped`) | consultas parametrizadas (anti-inyección); usar `db.get`, no `query().get` |
| Validación | **Pydantic v2** + `pydantic-settings` | valida entradas y centraliza config por entorno |
| Driver | **psycopg v3** (`postgresql+psycopg://`) | instalar `psycopg[binary]`; NO psycopg2 |
| Auth | **PyJWT** (HS256, alg fijado) + **bcrypt** | evitar passlib+bcrypt 4; nunca `algorithms` abierto |
| Rate limit | **slowapi** | frena fuerza bruta en `/auth/login` |
| Base | **PostgreSQL 16** | rol de app con permisos mínimos en prod |
| Orquestación | **Docker Compose** | contenedor **sin root**; healthcheck en `db` |

## Referencias (leer antes de generar código)

- `references/plantillas.md` — código canónico y **endurecido** de cada archivo
  (config con validación de secretos, seguridad con JWT+bcrypt+anti-enumeración,
  rate limiting, cabeceras de seguridad, Dockerfile sin root, docker-compose,
  etc.). Es la fuente de verdad.

---

## Seguridad (lo central de esta skill) 🔒

Checklist obligatorio. Cada punto tiene su implementación en plantillas.md.

### Secretos y configuración

- **`JWT_SECRET` fuerte y por entorno.** Generar con
  `python -c "import secrets; print(secrets.token_urlsafe(64))"`. **Arranque
  que falla** (`config.py`) si `ENTORNO=produccion` y el secreto sigue siendo el
  de por defecto o mide < 32 caracteres. Nunca hardcodear.
- **`.env` fuera del repo** (`.gitignore` + `.dockerignore`). Solo se versiona
  `.env.example` con valores de ejemplo, jamás reales.
- **Credenciales de BD por entorno**, contraseña robusta; en producción, rol de
  PostgreSQL con permisos mínimos (no superusuario) sobre su base.

### Tokens JWT

- **Algoritmo fijado**: `jwt.decode(..., algorithms=["HS256"])`. Nunca aceptar
  lista abierta ni `none` (evita el ataque *alg=none* y confusión HS/RS).
- **Vida corta**: access token de 30–60 min (`JWT_EXPIRA_MIN`). El token es
  **legible**: en `sub` va solo el `id` del usuario, nunca datos sensibles.
- Sin estado en el servidor; el front descarta el token al salir. Si se necesita
  revocación inmediata, añadir una denylist (nota en plantillas).

### Contraseñas y login

- **bcrypt** para hashear (coste por defecto 12). Enforzar **longitud mínima**
  (p. ej. 8–12) en el esquema Pydantic. Ojo: bcrypt trunca a 72 bytes.
- **Anti-enumeración de usuarios**: mismo mensaje de error para "correo no
  existe" y "contraseña incorrecta" (`credenciales_invalidas`), y **ejecutar
  siempre un verify** (contra un hash dummy si el usuario no existe) para no
  filtrar por tiempo qué correos están registrados.
- **Rate limiting** en `/auth/login` (slowapi, p. ej. 5/minuto por IP) contra
  fuerza bruta.

### Superficie HTTP

- **CORS restringido**: en producción, lista blanca explícita
  (`CORS_ORIGENES`); el comodín de `localhost` (regex) **solo** si
  `ENTORNO=desarrollo`. Nunca `allow_origins=["*"]` junto con
  `allow_credentials=True`.
- **Cabeceras de seguridad** (middleware): `X-Content-Type-Options: nosniff`,
  `X-Frame-Options: DENY`, `Referrer-Policy: no-referrer`.
- **HTTPS** en producción (terminación TLS en el proxy/ingress). Tokens solo por
  cabecera `Authorization`, jamás en la URL.
- **Docs**: en producción se pueden desactivar `/api/docs` y `/api/redoc`
  (dejar `openapi_url` si el front regenera tipos) según `ENTORNO`.

### Entradas y errores

- **Validar todo con Pydantic**: tipos estrictos, `max_length` en textos,
  `ge/gt` en números. Menos superficie de abuso.
- **Anti-inyección**: siempre ORM/consultas parametrizadas; **nunca** f-strings
  dentro de SQL/`text()`.
- **No filtrar información**: el manejador de `Exception` devuelve un 500
  genérico enveloped; nunca se exponen trazas ni mensajes internos.

### Contenedor y dependencias

- **Dockerfile sin root**: crear y usar un usuario no privilegiado (`appuser`).
  Imagen base *slim* y **versiones pinneadas**; sin secretos en la imagen
  (`.dockerignore`).
- Revisar dependencias periódicamente (`pip-audit`).

### Producción vs desarrollo

- **Migraciones con Alembic** en producción en lugar de `create_all` (que es
  cómodo solo para desarrollo/demo).
- Sembrar un usuario demo **solo fuera de producción**.

---

## El contrato con el front

- **Envelope** `{ ok, datos, error }` en toda respuesta (una implementación:
  `envelope.py` + 4 manejadores de excepción globales en `main.py`).
- **camelCase** en el JSON (`_Base` Pydantic con `alias_generator=to_camel` y
  serialización `by_alias=True`); columnas ORM en snake_case.
- **Auth**: `POST /api/auth/login` → `{ token, usuario }`; el resto protegido
  por la dependencia `usuario_actual` (basada en `HTTPBearer`, que además pinta
  el botón *Authorize* en Swagger).

## Estructura del proyecto (agnóstica de dominio)

```
<proyecto>-back/
├── app/
│   ├── main.py           # CORS + cabeceras seguridad + envelope (4 handlers) + Swagger + lifespan
│   ├── config.py         # pydantic-settings: ENTORNO + validación de secretos + CORS
│   ├── db.py             # engine + SessionLocal + Base + get_db
│   ├── seguridad.py      # bcrypt + JWT (alg fijado) + HTTPBearer + usuario_actual + anti-enumeración
│   ├── limites.py        # rate limiter (slowapi) compartido
│   ├── envelope.py       # ok(), error_json(), ErrorApi
│   ├── esquemas.py       # Pydantic camelCase + envelopes tipados + validaciones (longitudes, rangos)
│   ├── modelos.py        # tablas ORM del dominio  ← se adapta por proyecto
│   ├── negocio.py        # reglas de dominio puras  ← se adapta por proyecto
│   ├── semilla.py        # usuario demo (solo si ENTORNO != produccion) + datos del dominio
│   └── routers/          # auth (fijo) + <recurso> (se adapta)
├── Dockerfile            # sin root
├── docker-compose.yml    # db (postgres:16) + api
├── requirements.txt
├── .env.example          # sin secretos reales
├── .gitignore / .dockerignore
└── README.md
```

Prefijo global `/api`. Base: `FastAPI(openapi_url="/api/openapi.json", ...)`.

## Crear un proyecto nuevo — flujo

1. **Núcleo seguro (copiar sin cambios):** `requirements.txt`, `Dockerfile`,
   `docker-compose.yml`, `.env.example`, `config.py`, `db.py`, `envelope.py`,
   `seguridad.py`, `limites.py` y la base/envelopes de `esquemas.py`.
2. **Generar el secreto real** y ponerlo en `.env`
   (`ENTORNO=desarrollo` en local).
3. **Adaptar el dominio:** `modelos.py`, `negocio.py`, los esquemas de entrada/
   salida del recurso y sus routers CRUD (patrón `Recurso` en plantillas).
4. `main.py`: incluir los routers; el resto (CORS, cabeceras, handlers,
   lifespan, Swagger) ya viene resuelto.
5. `docker-compose up --build` y pasar la **checklist de verificación**.

Si el proyecto **ya existe**, no regenerar: auditar contra el checklist de
seguridad y completar lo que falte (¿secreto validado en prod? ¿rate limit en
login? ¿CORS restringido? ¿contenedor sin root?).

## Reglas de arquitectura (y por qué)

1. **Seguridad por defecto, no opcional.** El núcleo (`config`, `seguridad`,
   `limites`, handlers) se copia intacto; un proyecto nuevo hereda las
   protecciones sin “recordar” activarlas.
2. **Envelope en TODA respuesta.** Éxitos con `ok()`; errores con los 4
   manejadores. Nunca un dict crudo ni un 422 sin envelope.
3. **Un solo punto de auth.** `usuario_actual` protege todo lo de negocio y
   lanza `ErrorApi(..., 401)`; declararla con `HTTPBearer` da el *Authorize* de
   Swagger.
4. **Config por entorno con fail-fast.** `config.py` valida que en producción
   el secreto sea fuerte; si no, la app **no arranca**. Mejor caer que servir
   inseguro.
5. **camelCase en el borde, snake_case dentro.** Una sola convención de
   traducción (Pydantic `to_camel` + `by_alias`).
6. **Reglas de negocio aisladas** en `negocio.py` (funciones puras); los routers
   orquestan.
7. **Swagger es entregable.** Cada endpoint con `summary`, `description`,
   `response_model=Envelope[...]` y `responses` con `ErrorEnvelope`.

## Errores que este stack provoca (evitarlos activamente)

- Dejar el `JWT_SECRET` por defecto en producción → con la validación de
  `config.py` la app no arranca; **no** desactivar esa validación.
- `jwt.decode` sin `algorithms=["HS256"]` fijo → abre *alg=none*/confusión de
  algoritmos.
- `allow_origins=["*"]` con `allow_credentials=True` → CORS inseguro y además el
  navegador lo rechaza; usar lista blanca por entorno.
- Mensajes de login distintos para "no existe" vs "contraseña mala", o no
  hashear cuando el usuario no existe → enumeración de usuarios.
- Devolver modelos/dicts sin envelope o sin registrar los 4 exception handlers →
  el 422 sale sin `{ok,error}` y el front truena.
- `passlib[bcrypt]` con bcrypt 4.x → usar **bcrypt directo**.
- `psycopg2` con URL `postgresql+psycopg://` → instalar `psycopg[binary]` (v3).
- `db.query(Modelo).get(id)` (deprecado en 2.0) → `db.get(Modelo, id)`.
- Contenedor corriendo como root → Dockerfile debe crear y usar `appuser`.
- f-strings dentro de `text()`/SQL → inyección; usar siempre parámetros del ORM.

## Verificación antes de entregar

**Funcional**
- `docker-compose up --build`: `db` healthy + `api` arriba; `curl /api/salud`
  responde `{"ok":true,...}`.
- Swagger en `/api/docs`: login demo, botón **Authorize** y ejecución de un
  endpoint protegido con el token. `openapi.json` incluye `securitySchemes` y
  `Envelope_*`.
- Login correcto → `{token, usuario}`; login malo / sin token → 401 **con
  envelope**.
- Una mutación persiste en PostgreSQL (`docker exec ... psql -c "SELECT ..."`).

**Seguridad**
- Con `ENTORNO=produccion` y secreto por defecto, la app **NO arranca**
  (fail-fast).
- Repetir logins fallidos dispara el **rate limit** (429 enveloped).
- Login con correo inexistente y con contraseña mala dan el **mismo** error.
- CORS: una petición desde un origen no permitido es rechazada en producción.
- Respuestas incluyen `X-Content-Type-Options: nosniff` (y demás cabeceras).
- El contenedor corre como usuario **no root** (`docker exec ... whoami` ≠
  `root`).
- `.env` no está en el repo; `JWT_SECRET` y credenciales vienen del entorno.
