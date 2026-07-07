# Plantillas canónicas — backend seguro y reutilizable

Código endurecido y probado. El **núcleo de seguridad** (config, db, envelope,
seguridad, limites, esquemas base, main) se copia **sin cambios** entre
proyectos. Solo se adapta el dominio: `modelos.py`, `negocio.py`, los esquemas
del recurso y sus routers.

Recurso de ejemplo genérico: **`Recurso`** (reemplázalo por tu entidad:
`Ingrediente`, `Tarea`, `Producto`, …).

---

## requirements.txt

```
fastapi==0.115.6
uvicorn[standard]==0.34.0
sqlalchemy==2.0.36
psycopg[binary]==3.2.3
pydantic[email]==2.10.4
pydantic-settings==2.7.1
PyJWT==2.10.1
bcrypt==4.2.1
slowapi==0.1.9
```

## Dockerfile (sin root)

```dockerfile
FROM python:3.12-slim

ENV PYTHONUNBUFFERED=1 \
    PYTHONDONTWRITEBYTECODE=1

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY app ./app

# Usuario NO privilegiado
RUN useradd --create-home --uid 10001 appuser \
    && chown -R appuser:appuser /app
USER appuser

EXPOSE 8000

CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
```

## docker-compose.yml

```yaml
services:
  db:
    image: postgres:16-alpine
    environment:
      POSTGRES_USER: ${POSTGRES_USER:-appdb}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD:-cambia-esta-contrasena}
      POSTGRES_DB: ${POSTGRES_DB:-appdb}
    ports:
      - "5432:5432"
    volumes:
      - pgdata:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U ${POSTGRES_USER:-appdb} -d ${POSTGRES_DB:-appdb}"]
      interval: 5s
      timeout: 5s
      retries: 10

  api:
    build: .
    environment:
      ENTORNO: ${ENTORNO:-desarrollo}
      DATABASE_URL: postgresql+psycopg://${POSTGRES_USER:-appdb}:${POSTGRES_PASSWORD:-cambia-esta-contrasena}@db:5432/${POSTGRES_DB:-appdb}
      JWT_SECRET: ${JWT_SECRET:?define JWT_SECRET en .env}   # obligatorio
      CORS_ORIGENES: ${CORS_ORIGENES:-http://localhost:5173,http://localhost:4173}
    ports:
      - "8000:8000"
    depends_on:
      db:
        condition: service_healthy

volumes:
  pgdata:
```

## .env.example (sin secretos reales)

```
# Genera el secreto con:
#   python -c "import secrets; print(secrets.token_urlsafe(64))"
ENTORNO=desarrollo
JWT_SECRET=cambia-esto-en-produccion
JWT_EXPIRA_MIN=60

POSTGRES_USER=appdb
POSTGRES_PASSWORD=cambia-esta-contrasena
POSTGRES_DB=appdb
DATABASE_URL=postgresql+psycopg://appdb:cambia-esta-contrasena@localhost:5432/appdb

DEMO_CORREO=demo@ejemplo.com
DEMO_CONTRASENA=demo1234

CORS_ORIGENES=http://localhost:5173,http://localhost:4173
```

## .gitignore

```
__pycache__/
*.py[cod]
.venv/
.env
```

---

## app/config.py (config por entorno + fail-fast de secretos)

```python
from pydantic_settings import BaseSettings, SettingsConfigDict

SECRETO_INSEGURO = "cambia-esto-en-produccion"


class Configuracion(BaseSettings):
    entorno: str = "desarrollo"            # "desarrollo" | "produccion"
    database_url: str = "postgresql+psycopg://appdb:appdb@localhost:5432/appdb"
    jwt_secret: str = SECRETO_INSEGURO
    jwt_expira_min: int = 60               # access token de vida corta
    demo_correo: str = "demo@ejemplo.com"
    demo_contrasena: str = "demo1234"
    cors_origenes: str = "http://localhost:5173,http://localhost:4173"

    model_config = SettingsConfigDict(env_file=".env", extra="ignore")

    @property
    def es_produccion(self) -> bool:
        return self.entorno.lower().startswith("prod")

    @property
    def lista_cors(self) -> list[str]:
        return [o.strip() for o in self.cors_origenes.split(",") if o.strip()]

    def validar_seguridad(self) -> None:
        """En producción: la app NO arranca con un secreto inseguro."""
        if self.es_produccion:
            if self.jwt_secret == SECRETO_INSEGURO or len(self.jwt_secret) < 32:
                raise RuntimeError(
                    "JWT_SECRET inseguro en producción. Genera uno con "
                    "`python -c \"import secrets; print(secrets.token_urlsafe(64))\"`."
                )


config = Configuracion()
config.validar_seguridad()
```

## app/db.py

```python
from collections.abc import Iterator

from sqlalchemy import create_engine
from sqlalchemy.orm import Session, declarative_base, sessionmaker

from app.config import config

engine = create_engine(config.database_url, pool_pre_ping=True, future=True)
SessionLocal = sessionmaker(bind=engine, autoflush=False, autocommit=False)
Base = declarative_base()


def get_db() -> Iterator[Session]:
    db = SessionLocal()
    try:
        yield db
    finally:
        db.close()
```

## app/envelope.py

```python
from typing import Any

from fastapi.encoders import jsonable_encoder
from fastapi.responses import JSONResponse


class ErrorApi(Exception):
    def __init__(self, codigo: str, mensaje: str, status: int = 400) -> None:
        super().__init__(mensaje)
        self.codigo = codigo
        self.mensaje = mensaje
        self.status = status


def ok(datos: Any = None, status: int = 200) -> JSONResponse:
    return JSONResponse(
        status_code=status,
        content={"ok": True, "datos": jsonable_encoder(datos, by_alias=True), "error": None},
    )


def error_json(codigo: str, mensaje: str, status: int) -> JSONResponse:
    return JSONResponse(
        status_code=status,
        content={"ok": False, "datos": None, "error": {"codigo": codigo, "mensaje": mensaje}},
    )
```

## app/limites.py (rate limiter compartido)

```python
from slowapi import Limiter
from slowapi.util import get_remote_address

# Limita por IP de origen. Se usa como decorador en /auth/login.
limiter = Limiter(key_func=get_remote_address)
```

## app/seguridad.py (JWT alg fijado + bcrypt + anti-enumeración)

```python
from datetime import datetime, timedelta, timezone

import bcrypt
import jwt
from fastapi import Depends
from fastapi.security import HTTPAuthorizationCredentials, HTTPBearer
from sqlalchemy.orm import Session

from app.config import config
from app.db import get_db
from app.envelope import ErrorApi
from app.modelos import Usuario

ALGORITMO = "HS256"

# Hash "señuelo" para gastar el mismo tiempo aunque el usuario NO exista
# (evita enumeración por tiempo de respuesta).
_HASH_SENUELO = bcrypt.hashpw(b"usuario-inexistente", bcrypt.gensalt()).decode()

esquema_bearer = HTTPBearer(auto_error=False, description="Token JWT del login")


def hash_contrasena(contrasena: str) -> str:
    return bcrypt.hashpw(contrasena.encode(), bcrypt.gensalt()).decode()


def verificar_contrasena(contrasena: str, hash_guardado: str) -> bool:
    try:
        return bcrypt.checkpw(contrasena.encode(), hash_guardado.encode())
    except ValueError:
        return False


def autenticar(db: Session, correo: str, contrasena: str) -> Usuario:
    """Login resistente a enumeración: mismo error y mismo coste de tiempo
    exista o no el usuario."""
    usuario = db.query(Usuario).filter(Usuario.correo == correo).first()
    hash_ref = usuario.hash_contrasena if usuario else _HASH_SENUELO
    valido = verificar_contrasena(contrasena, hash_ref)
    if usuario is None or not valido:
        raise ErrorApi("credenciales_invalidas", "Correo o contraseña incorrectos", 401)
    return usuario


def crear_token(usuario_id: str) -> str:
    expira = datetime.now(timezone.utc) + timedelta(minutes=config.jwt_expira_min)
    return jwt.encode({"sub": usuario_id, "exp": expira}, config.jwt_secret, algorithm=ALGORITMO)


def leer_token(token: str) -> dict:
    # algorithms fijo: bloquea alg=none y confusión HS/RS.
    return jwt.decode(token, config.jwt_secret, algorithms=[ALGORITMO])


def usuario_actual(
    credenciales: HTTPAuthorizationCredentials | None = Depends(esquema_bearer),
    db: Session = Depends(get_db),
) -> Usuario:
    if credenciales is None or not credenciales.credentials:
        raise ErrorApi("no_autorizado", "Falta el token de sesión", 401)
    try:
        payload = leer_token(credenciales.credentials)
    except jwt.PyJWTError:
        raise ErrorApi("token_invalido", "Token inválido o expirado", 401)
    usuario = db.get(Usuario, payload.get("sub"))
    if usuario is None:
        raise ErrorApi("no_autorizado", "La sesión ya no es válida", 401)
    return usuario
```

> **Revocación inmediata (opcional):** para poder invalidar tokens antes de que
> expiren, guarda un `jti` en el payload y una denylist (tabla o Redis);
> `usuario_actual` rechaza los `jti` revocados.

## app/esquemas.py (camelCase + validaciones + envelopes tipados)

```python
from typing import Generic, TypeVar

from pydantic import BaseModel, ConfigDict, EmailStr, Field
from pydantic.alias_generators import to_camel


class _Base(BaseModel):
    model_config = ConfigDict(
        alias_generator=to_camel, populate_by_name=True, from_attributes=True
    )


# --- Auth (validaciones de entrada: email válido + longitud de contraseña) ---
class LoginIn(_Base):
    correo: EmailStr
    contrasena: str = Field(min_length=8, max_length=128)
    model_config = ConfigDict(
        alias_generator=to_camel, populate_by_name=True, from_attributes=True,
        json_schema_extra={"example": {"correo": "demo@ejemplo.com", "contrasena": "demo1234"}},
    )


class UsuarioOut(_Base):
    id: str
    nombre: str
    correo: EmailStr


class RespuestaLogin(_Base):
    token: str
    usuario: UsuarioOut


# --- Recurso genérico (reemplázalo por tu dominio) ---
class RecursoOut(_Base):
    id: str
    nombre: str
    descripcion: str | None = None


class RecursoIn(_Base):
    nombre: str = Field(min_length=1, max_length=120)
    descripcion: str | None = Field(default=None, max_length=1000)


class RecursoUpdate(_Base):
    nombre: str | None = Field(default=None, min_length=1, max_length=120)
    descripcion: str | None = Field(default=None, max_length=1000)


# --- Envelope { ok, datos, error } para documentar Swagger ---
T = TypeVar("T")


class Envelope(BaseModel, Generic[T]):
    ok: bool = True
    datos: T
    error: None = None


class EnvelopeVacio(BaseModel):
    ok: bool = True
    datos: None = None
    error: None = None


class DetalleError(BaseModel):
    codigo: str = Field(examples=["no_autorizado"])
    mensaje: str = Field(examples=["Falta el token de sesión"])


class ErrorEnvelope(BaseModel):
    ok: bool = False
    datos: None = None
    error: DetalleError


RESP_401 = {401: {"model": ErrorEnvelope, "description": "No autenticado / token inválido"}}
RESP_404 = {404: {"model": ErrorEnvelope, "description": "Recurso no encontrado"}}
RESP_422 = {422: {"model": ErrorEnvelope, "description": "Datos de entrada inválidos"}}
RESP_429 = {429: {"model": ErrorEnvelope, "description": "Demasiados intentos"}}
```

## app/modelos.py (adaptar al dominio)

```python
from sqlalchemy import String, Text
from sqlalchemy.orm import Mapped, mapped_column

from app.db import Base


class Usuario(Base):
    __tablename__ = "usuarios"
    id: Mapped[str] = mapped_column(String, primary_key=True)
    nombre: Mapped[str] = mapped_column(String, nullable=False)
    correo: Mapped[str] = mapped_column(String, unique=True, index=True, nullable=False)
    hash_contrasena: Mapped[str] = mapped_column(String, nullable=False)


class Recurso(Base):
    __tablename__ = "recursos"
    id: Mapped[str] = mapped_column(String, primary_key=True)
    nombre: Mapped[str] = mapped_column(String, nullable=False, index=True)
    descripcion: Mapped[str | None] = mapped_column(Text, nullable=True)
```

## app/routers/auth.py (con rate limiting)

```python
from fastapi import APIRouter, Depends, Request
from sqlalchemy.orm import Session

from app.db import get_db
from app.envelope import ok
from app.esquemas import (RESP_401, RESP_422, RESP_429, Envelope, LoginIn,
                          RespuestaLogin, UsuarioOut)
from app.limites import limiter
from app.modelos import Usuario
from app.seguridad import autenticar, crear_token, usuario_actual

router = APIRouter(prefix="/api/auth", tags=["auth"])


@router.post(
    "/login",
    summary="Iniciar sesión",
    description="Devuelve un token JWT. Limitado a 5 intentos por minuto por IP.",
    response_model=Envelope[RespuestaLogin],
    responses={**RESP_401, **RESP_422, **RESP_429},
)
@limiter.limit("5/minute")               # anti fuerza bruta
def login(request: Request, datos: LoginIn, db: Session = Depends(get_db)):
    usuario = autenticar(db, datos.correo, datos.contrasena)  # error uniforme
    return ok({"token": crear_token(usuario.id), "usuario": UsuarioOut.model_validate(usuario)})


@router.get("/yo", summary="Usuario actual", response_model=Envelope[UsuarioOut],
            responses={**RESP_401})
def yo(usuario: Usuario = Depends(usuario_actual)):
    return ok(UsuarioOut.model_validate(usuario))
```

> `slowapi` exige que la función reciba `request: Request` para leer la IP.

## app/routers/recurso.py (patrón CRUD protegido)

```python
import uuid
from fastapi import APIRouter, Depends
from sqlalchemy.orm import Session

from app.db import get_db
from app.envelope import ErrorApi, ok
from app.esquemas import (RESP_401, RESP_404, RESP_422, Envelope, EnvelopeVacio,
                          RecursoIn, RecursoOut, RecursoUpdate)
from app.modelos import Recurso, Usuario
from app.seguridad import usuario_actual

router = APIRouter(prefix="/api/recursos", tags=["recursos"], responses={**RESP_401})


def _buscar(db: Session, id: str) -> Recurso:
    r = db.get(Recurso, id)                 # 2.0: db.get, NO query().get
    if r is None:
        raise ErrorApi("no_encontrado", "El recurso no existe", 404)
    return r


@router.get("", summary="Listar", response_model=Envelope[list[RecursoOut]])
def listar(busqueda: str = "", db: Session = Depends(get_db),
           _: Usuario = Depends(usuario_actual)):
    q = db.query(Recurso)
    if busqueda:
        q = q.filter(Recurso.nombre.ilike(f"%{busqueda}%"))   # parametrizado por el ORM
    return ok([RecursoOut.model_validate(r) for r in q.order_by(Recurso.nombre).all()])


@router.post("", status_code=201, summary="Crear", response_model=Envelope[RecursoOut],
             responses={**RESP_422})
def crear(datos: RecursoIn, db: Session = Depends(get_db), _: Usuario = Depends(usuario_actual)):
    r = Recurso(id=f"rec-{uuid.uuid4().hex[:8]}", **datos.model_dump())
    db.add(r); db.commit(); db.refresh(r)
    return ok(RecursoOut.model_validate(r), status=201)


@router.patch("/{id}", summary="Editar", response_model=Envelope[RecursoOut],
              responses={**RESP_404, **RESP_422})
def editar(id: str, datos: RecursoUpdate, db: Session = Depends(get_db),
           _: Usuario = Depends(usuario_actual)):
    r = _buscar(db, id)
    for campo, valor in datos.model_dump(exclude_unset=True).items():
        setattr(r, campo, valor)
    db.commit(); db.refresh(r)
    return ok(RecursoOut.model_validate(r))


@router.delete("/{id}", summary="Eliminar", response_model=EnvelopeVacio, responses={**RESP_404})
def eliminar(id: str, db: Session = Depends(get_db), _: Usuario = Depends(usuario_actual)):
    db.delete(_buscar(db, id)); db.commit()
    return ok(None)
```

## app/semilla.py (demo solo fuera de producción)

```python
from sqlalchemy.orm import Session

from app.config import config
from app.modelos import Usuario
from app.seguridad import hash_contrasena


def sembrar(db: Session) -> None:
    if config.es_produccion:
        return                               # nunca sembrar demo en prod
    if db.query(Usuario).count() == 0:
        db.add(Usuario(id="u-1", nombre="Demo", correo=config.demo_correo,
                       hash_contrasena=hash_contrasena(config.demo_contrasena)))
    db.commit()
```

## app/main.py (CORS por entorno + cabeceras + envelope + rate limit + Swagger)

```python
import time
from contextlib import asynccontextmanager

from fastapi import FastAPI, Request
from fastapi.exceptions import RequestValidationError
from fastapi.middleware.cors import CORSMiddleware
from slowapi.errors import RateLimitExceeded
from sqlalchemy import text
from sqlalchemy.exc import OperationalError
from starlette.exceptions import HTTPException as StarletteHTTPException

from app.config import config
from app.db import Base, SessionLocal, engine
from app.envelope import ErrorApi, error_json, ok
from app.limites import limiter
from app.routers import auth, recurso
from app.semilla import sembrar
from app import modelos  # noqa: F401  (registra tablas para create_all)


def _esperar_db(intentos: int = 30, espera: float = 2.0) -> None:
    for i in range(1, intentos + 1):
        try:
            with engine.connect() as con:
                con.execute(text("SELECT 1"))
            return
        except OperationalError:
            print(f"⏳ Esperando a PostgreSQL… {i}/{intentos}")
            time.sleep(espera)
    raise RuntimeError("No se pudo conectar a PostgreSQL")


@asynccontextmanager
async def lifespan(app: FastAPI):
    _esperar_db()
    Base.metadata.create_all(bind=engine)   # en prod: usar Alembic
    db = SessionLocal()
    try:
        sembrar(db)
    finally:
        db.close()
    yield


# En producción se ocultan los docs interactivos (se deja el openapi.json).
docs_url = None if config.es_produccion else "/api/docs"
redoc_url = None if config.es_produccion else "/api/redoc"

app = FastAPI(
    title="API",
    version="1.0.0",
    description="API con envelope { ok, datos, error } y JWT Bearer. "
                "Haz login y pulsa Authorize 🔒 con el token.",
    lifespan=lifespan,
    openapi_url="/api/openapi.json",
    docs_url=docs_url,
    redoc_url=redoc_url,
)

# Rate limiting (slowapi): registra el limiter y deja que su excepción suba
# como HTTPException 429 (la envolvemos abajo en el manejador de HTTPException).
app.state.limiter = limiter

# CORS: en dev, comodín localhost; en prod SOLO la lista blanca explícita.
cors_kwargs = dict(
    allow_origins=config.lista_cors,
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)
if not config.es_produccion:
    cors_kwargs["allow_origin_regex"] = r"https?://(localhost|127\.0\.0\.1)(:\d+)?"
app.add_middleware(CORSMiddleware, **cors_kwargs)


# Cabeceras de seguridad en todas las respuestas.
@app.middleware("http")
async def cabeceras_seguridad(request: Request, call_next):
    resp = await call_next(request)
    resp.headers["X-Content-Type-Options"] = "nosniff"
    resp.headers["X-Frame-Options"] = "DENY"
    resp.headers["Referrer-Policy"] = "no-referrer"
    return resp


# --- Manejadores de excepción: todo en envelope ---
@app.exception_handler(ErrorApi)
async def _error_api(_: Request, exc: ErrorApi):
    return error_json(exc.codigo, exc.mensaje, exc.status)


@app.exception_handler(RateLimitExceeded)
async def _rate_limit(_: Request, exc: RateLimitExceeded):
    return error_json("demasiados_intentos", "Demasiados intentos, espera un momento", 429)


@app.exception_handler(RequestValidationError)
async def _validacion(_: Request, exc: RequestValidationError):
    return error_json("datos_invalidos", "Datos de entrada inválidos", 422)


@app.exception_handler(StarletteHTTPException)
async def _http(_: Request, exc: StarletteHTTPException):
    codigo = "no_encontrado" if exc.status_code == 404 else "error_http"
    return error_json(codigo, str(exc.detail), exc.status_code)


@app.exception_handler(Exception)
async def _interno(_: Request, exc: Exception):
    return error_json("error_interno", "Error interno del servidor", 500)


app.include_router(auth.router)
app.include_router(recurso.router)


@app.get("/api/salud", tags=["salud"])
def salud():
    return ok({"estado": "ok"})
```

---

## Comandos

```bash
# Generar un JWT_SECRET fuerte
python -c "import secrets; print(secrets.token_urlsafe(64))"

docker-compose up --build            # levantar (db + api)
curl http://localhost:8000/api/salud # comprobar
docker-compose logs -f api           # logs
docker exec <proyecto>-api-1 whoami  # debe decir "appuser", NO root
docker-compose down -v               # parar y borrar la BD

# consola de la base
docker exec -it <proyecto>-db-1 psql -U appdb -d appdb
```
