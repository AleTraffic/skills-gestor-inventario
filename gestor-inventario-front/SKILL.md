---
name: gestor-inventario-front
description: Crea y hace crecer el frontend del proyecto "Gestor de Inventario" (panel de inventario de una cocina/pizzería con tema pastel fresa) usando React 19 + Vite + TypeScript strict + React Router v7 + TanStack Query + Zustand + Tailwind v4 con pnpm, conectado a una API con envelope {ok, datos, error} y JWT Bearer. Usar SIEMPRE que el usuario pida crear el front de su gestor de inventario, montar el proyecto desde cero, maquetar el panel (KPIs, alertas de stock, tabla de existencias, ventas de la semana, más usados), implementar ingredientes/ajustes/mermas/ventas, el modal o el login, o cuando mencione este stack (React+Vite, TanStack Query, Zustand, Tailwind v4, pnpm) en el contexto de su proyecto — aunque no nombre esta skill.
---

# Gestor de Inventario — Frontend

Propósito: construir el frontend completo del Gestor de Inventario del
usuario, fiel al diseño de referencia (HTML standalone en `design-source/`) y
con sus convenciones de arquitectura, de modo que cualquier sesión futura
produzca el mismo proyecto.

El backend contraparte (fuera del alcance de esta skill) es una API Python:
núcleo con SQLAlchemy 2.0 async + Pydantic v2, JWT firmado con python-jose,
contraseñas con argon2, PostgreSQL 16 + Alembic, orquestado con Docker
Compose. Para el front eso se traduce en exactamente dos supuestos: **toda
respuesta llega en el envelope `{ ok, datos, error }`** y **toda ruta de
negocio exige `Authorization: Bearer <token>`** (públicas: `/auth/login`,
`/health`, `/ready`). El front nunca implementa nada del backend; solo
consume ese contrato vía `VITE_API_URL`.

Idioma: dominio en **español** (`ingredientes`, `mermas`,
`iniciarSesion`, `caracteristicas/`); APIs de librerías en inglés
(`useQuery`, `router`, `store`). No traducir nombres de framework.

## Stack fijo (no sustituir piezas)

| Pieza | Elección | Trampa de versión |
|---|---|---|
| Base | React 19 + Vite + TypeScript **strict** | plantilla `react-ts` de Vite |
| Rutas | React Router **v7** | paquete `react-router`; `react-router-dom` ya NO existe |
| Datos del servidor | TanStack Query v5 | sintaxis de objeto `useQuery({ queryKey, queryFn })` |
| Estado del cliente | Zustand v5 | `persist` SOLO en la sesión; el modal/toast no se persisten |
| Estilos | Tailwind **v4** | plugin `@tailwindcss/vite` + `@theme` en CSS; SIN `tailwind.config.js` ni PostCSS |
| Paquetes | **pnpm** | nunca npm/npx; scripts sin `run` (`pnpm dev`) |

## Referencias de esta skill (leer antes de generar código)

- `references/diseno.md` — el sistema de diseño extraído del HTML de
  referencia: bloque `@theme` completo (paleta fresa/menta/mantequilla,
  tipografías Mochiy Pop One + Zen Maru Gothic, radios XL, sombras rosadas),
  recetas de cada componente y la anatomía exacta de la pantalla Panel.
  Leerlo SIEMPRE antes de maquetar cualquier cosa visible.
- `references/plantillas.md` — código canónico listo para copiar: config de
  Vite/TS, cliente API con envelope, auth, providers, router, stores de UI y
  las características del dominio con sus hooks.

## Modelo de dominio (lo que la UI espera)

Extraído de los bindings del diseño; los esquemas Pydantic del backend deben
reflejarlo:

- **Ingrediente**: `id`, `nombre`, `categoria`, `stock`, `minimo`, `unidad`
  (kg, g, l, pza…), `costoUnitario`.
  Derivados que se calculan en el front (nunca se guardan en un store):
  `estado` = agotado si `stock === 0`, bajo si `stock < minimo`, en stock en
  otro caso; `valor` = `stock × costoUnitario`; `porcentajeBarra` =
  `min(stock / (minimo × 2), 1)` para la barra de nivel.
- **Movimientos** que descuentan/ajustan stock:
  - *Ajuste*: fija el stock a un valor (`{ stock }`).
  - *Merma*: resta cantidad con motivo (`{ cantidad, motivo }`; motivos:
    caducidad, daño, error de conteo, otro).
  - *Venta*: registra una salida por producto vendido
    (`{ tamano: chica|mediana|grande, cantidad }`); el backend descuenta los
    ingredientes de la receta y responde el detalle del descuento.
- **Estadísticas**: KPIs (valor del inventario, ventas de hoy, número de
  alertas, ingrediente estrella), barras de ventas de la semana y top de
  ingredientes más usados.
- **Alertas**: ingredientes con `estado !== 'en_stock'`; el diseño las pinta
  arriba de la tabla con acción "Reabastecer" (abre el modal de ajuste).

### Contrato de endpoints esperado

`POST /auth/login` · `GET /auth/yo` · `GET /ingredientes?busqueda=&categoria=`
· `POST /ingredientes` · `PATCH /ingredientes/{id}` · `DELETE
/ingredientes/{id}` · `POST /ingredientes/{id}/ajustar` · `POST
/ingredientes/{id}/mermas` · `POST /ventas` · `GET /estadisticas`.
Si el backend expone rutas distintas, adaptar SOLO `api.ts` de cada
característica — por eso existen.

## Estructura del proyecto

```
src/
├── app/                        # router.tsx, providers.tsx
├── compartido/
│   ├── api/                    # cliente.ts (envelope + token + 401), tipos.ts, esquema.d.ts
│   ├── componentes/            # Boton, Insignia, Tarjeta, Modal, Toast…
│   └── ui/store.ts             # Zustand SIN persist: modal multiuso + toast
├── caracteristicas/
│   ├── auth/                   # store.ts (persist), api.ts, hooks.ts, componentes/PaginaLogin
│   ├── ingredientes/           # api.ts, hooks.ts, componentes/ (tabla, chips, alertas, formularios)
│   ├── ventas/                 # api.ts, hooks.ts, componentes/ModalVenta
│   └── estadisticas/           # api.ts, hooks.ts, componentes/ (KPIs, BarrasSemana, TopUsados)
├── main.tsx
└── index.css                   # @import tailwindcss + fuentes + @theme (de diseno.md)
```

Rutas: `/login` pública; `/` (Panel) protegida por layout `RutaProtegida`.
El Panel es una sola pantalla que compone: header sticky → KPIs → alertas →
tabla de existencias → ventas de la semana + más usados. El modal y el toast
viven a nivel de layout, controlados por `compartido/ui/store.ts`.

## Crear el proyecto — flujo

```bash
pnpm create vite gestor-inventario-front --template react-ts
cd gestor-inventario-front
pnpm add react-router @tanstack/react-query zustand
pnpm add tailwindcss @tailwindcss/vite
pnpm add -D openapi-typescript
corepack use pnpm@latest        # fija "packageManager"
```

1. Copiar `vite.config.ts` y los `paths` de `tsconfig.app.json` de
   plantillas.md (el alias `@` necesita ambos o `pnpm build` falla).
2. Crear `src/index.css`: import de Tailwind + fuentes de Google + el bloque
   `@theme` COMPLETO de diseno.md. Sin este paso nada se verá como el diseño.
3. Capa API (`tipos.ts`, `cliente.ts`), luego auth (store + api + hooks +
   PaginaLogin), luego `providers.tsx` y `router.tsx`.
4. Store de UI (modal + toast) y componentes compartidos básicos.
5. Características en este orden: ingredientes (tabla primero) →
   estadísticas → ventas. Cada una: `api.ts` → `hooks.ts` → componentes.
6. `.env.example` con `VITE_API_URL=http://localhost:8000/api`; correr
   `pnpm tipos:api` cuando el backend esté arriba.

Si el proyecto **ya existe**, no regenerar: diagnosticar qué falta contra
esta estructura y completar solo eso.

## Reglas de arquitectura (y por qué)

1. **Un solo punto de fetch.** Nada fuera de `compartido/api/cliente.ts`
   llama `fetch`: ahí viven URL base, envelope, token y el 401 que cierra
   sesión. Cambio de backend = un archivo.
2. **Query es dueño del servidor; Zustand, del cliente.** Ingredientes,
   estadísticas y alertas viven en TanStack Query. Zustand guarda solo
   sesión (con `persist`) y UI (modal, toast, sin `persist`). Duplicar datos
   del servidor en Zustand crea dos fuentes de verdad que se desincronizan.
3. **Invalidación cruzada.** Toda mutación que toca stock (crear/editar/
   eliminar ingrediente, ajuste, merma, venta) invalida `['ingredientes']` Y
   `['estadisticas']` en `onSuccess`: los KPIs, las alertas y las barras
   dependen del mismo stock que la tabla.
4. **Derivados se calculan, no se guardan.** `estado`, `valor` y
   `porcentajeBarra` salen de funciones puras sobre el Ingrediente (ver
   plantillas.md); guardarlos invita a que queden obsoletos.
5. **Modal multiuso como unión discriminada.** Un solo estado
   `{ tipo: 'ingrediente' | 'ajuste' | 'merma' | 'venta' | null, … }` en el
   store de UI; el diseño usa un único modal con 4 modos y esto lo refleja
   sin cuatro booleanos que puedan contradecirse.
6. **`Envelope<T>` discriminado + `ApiError`.** TS obliga a chequear `ok`;
   los hooks reciben datos limpios o excepción con `codigo`.
7. **Tipos desde el contrato.** `pnpm tipos:api` regenera `esquema.d.ts`
   desde `/api/openapi.json`; los cambios del backend rompen en compilación.

## Errores que este stack provoca (evitarlos activamente)

- Importar de `react-router-dom` → v7 es `react-router` (+
  `react-router/dom` para `RouterProvider`).
- Crear `tailwind.config.js` o configurar PostCSS → v4 usa `@theme` en CSS.
- Poner la lista de ingredientes en Zustand → va en Query (regla 2).
- Olvidar invalidar `['estadisticas']` tras una venta/merma → KPIs y barras
  quedan viejos aunque la tabla se refresque (regla 3).
- Token en `localStorage` a mano → lo hace `persist` del store de auth.
- `npm install` / `npx` → siempre `pnpm` / `pnpm dlx`; aviso
  "Ignored build scripts" de pnpm 10 (esbuild): funciona igual;
  `pnpm approve-builds` solo si molesta.
- Colores/radios/sombras a mano ("un rosa parecido") → SIEMPRE los tokens
  del `@theme`; el diseño vive en variables, no en valores sueltos.

## Verificación antes de entregar

- `pnpm build` compila sin errores de TS strict.
- El login guarda sesión, sobrevive a recargar y un 401 expulsa a `/login`.
- La pantalla usa las fuentes y paleta del `@theme` (fondo `rubor-050`
  #FFF5F8, primario fresa #FF8FB1) — si se ve blanco/azul genérico, faltó el
  paso 2 del flujo.
- Registrar una venta actualiza tabla, KPIs, alertas y barras sin recargar.
- Ni `react-router-dom` ni `tailwind.config.js` existen en el repo;
  `pnpm-lock.yaml` commiteado; `.env` fuera del repo (solo `.env.example`).
