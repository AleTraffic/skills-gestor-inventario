# Plantillas canónicas — Gestor de Inventario (front)

Código listo para copiar. El bloque `@theme` de `index.css` vive en
`diseno.md`; aquí va todo lo demás.

## Índice

1. [package.json](#packagejson)
2. [vite.config.ts + tsconfig](#viteconfigts--tsconfig)
3. [src/index.css](#srcindexcss)
4. [src/vite-env.d.ts y .env.example](#srcvite-envdts-y-envexample)
5. [Capa API](#capa-api)
6. [Auth](#auth)
7. [Store de UI: modal multiuso + toast](#store-de-ui)
8. [Providers, router y main](#providers-router-y-main)
9. [Característica ingredientes (con derivados)](#característica-ingredientes)
10. [Ventas y estadísticas (invalidación cruzada)](#ventas-y-estadísticas)

---

## package.json

```json
{
  "name": "gestor-inventario-front",
  "private": true,
  "version": "0.0.0",
  "type": "module",
  "engines": { "node": ">=20" },
  "scripts": {
    "dev": "vite",
    "build": "tsc -b && vite build",
    "preview": "vite preview",
    "tipos:api": "openapi-typescript http://localhost:8000/api/openapi.json -o src/compartido/api/esquema.d.ts"
  }
}
```

`"packageManager"` lo agrega `corepack use pnpm@latest` con la versión
exacta. Commitear `pnpm-lock.yaml` (en CI, pnpm activa `--frozen-lockfile`
al detectar la variable `CI`).

## vite.config.ts + tsconfig

```ts
// vite.config.ts
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'
import tailwindcss from '@tailwindcss/vite'

export default defineConfig({
  plugins: [react(), tailwindcss()],
  resolve: { alias: { '@': '/src' } },
})
```

```jsonc
// tsconfig.app.json — dentro de compilerOptions (sin esto, `pnpm build` falla)
"baseUrl": ".",
"paths": { "@/*": ["src/*"] }
```

## src/index.css

```css
/* 1º las fuentes (los @import CSS deben ir antes que todo lo demás) */
@import url('https://fonts.googleapis.com/css2?family=Mochiy+Pop+One&family=Zen+Maru+Gothic:wght@400;500;700;900&display=swap');
/* 2º Tailwind */
@import "tailwindcss";

/* 3º pegar aquí el bloque @theme COMPLETO de references/diseno.md */

body {
  background: var(--color-rubor-050);
  color: var(--color-ciruela-700);
  font-family: var(--font-texto);
}
```

## src/vite-env.d.ts y .env.example

```ts
/// <reference types="vite/client" />
interface ImportMetaEnv {
  readonly VITE_API_URL: string
}
interface ImportMeta {
  readonly env: ImportMetaEnv
}
```

```bash
# .env.example (commitear este; .env nunca)
VITE_API_URL=http://localhost:8000/api
```

## Capa API

```ts
// src/compartido/api/tipos.ts
export interface ErrorApi {
  codigo: string
  mensaje: string
}

// Unión discriminada: TS obliga a chequear `ok` antes de usar `datos`
export type Envelope<T> =
  | { ok: true; datos: T; error: null }
  | { ok: false; datos: null; error: ErrorApi }
```

```ts
// src/compartido/api/cliente.ts — ÚNICO punto de fetch de la app
import type { Envelope } from './tipos'
import { useAuthStore } from '@/caracteristicas/auth/store'

const BASE = import.meta.env.VITE_API_URL

export class ApiError extends Error {
  constructor(
    public codigo: string,
    mensaje: string,
    public status: number,
  ) {
    super(mensaje)
    this.name = 'ApiError'
  }
}

export async function api<T>(ruta: string, init?: RequestInit): Promise<T> {
  const token = useAuthStore.getState().token

  const res = await fetch(`${BASE}${ruta}`, {
    ...init,
    headers: {
      'Content-Type': 'application/json',
      ...(token && { Authorization: `Bearer ${token}` }),
      ...init?.headers,
    },
  })

  const cuerpo = (await res.json()) as Envelope<T>

  if (!cuerpo.ok) {
    if (res.status === 401) useAuthStore.getState().cerrarSesion()
    throw new ApiError(cuerpo.error.codigo, cuerpo.error.mensaje, res.status)
  }
  return cuerpo.datos
}
```

(`cliente.ts` importa el store; el store no importa nada de la capa API —
sin ciclos.)

## Auth

```ts
// src/caracteristicas/auth/store.ts
import { create } from 'zustand'
import { persist } from 'zustand/middleware'

export interface Usuario {
  id: string
  nombre: string
  correo: string
}

interface AuthState {
  token: string | null
  usuario: Usuario | null
  iniciarSesion: (token: string, usuario: Usuario) => void
  cerrarSesion: () => void
}

export const useAuthStore = create<AuthState>()(
  persist(
    (set) => ({
      token: null,
      usuario: null,
      iniciarSesion: (token, usuario) => set({ token, usuario }),
      cerrarSesion: () => set({ token: null, usuario: null }),
    }),
    { name: 'sesion' },
  ),
)
```

```ts
// src/caracteristicas/auth/api.ts
import { api } from '@/compartido/api/cliente'
import type { Usuario } from './store'

export interface Credenciales {
  correo: string
  contrasena: string
}
export interface RespuestaLogin {
  token: string
  usuario: Usuario
}

export const login = (credenciales: Credenciales) =>
  api<RespuestaLogin>('/auth/login', {
    method: 'POST',
    body: JSON.stringify(credenciales),
  })

export const obtenerYo = () => api<Usuario>('/auth/yo')
```

```ts
// src/caracteristicas/auth/hooks.ts
import { useMutation, useQuery } from '@tanstack/react-query'
import { login, obtenerYo, type Credenciales } from './api'
import { useAuthStore } from './store'

export function useLogin() {
  const iniciarSesion = useAuthStore((s) => s.iniciarSesion)
  return useMutation({
    mutationFn: (c: Credenciales) => login(c),
    onSuccess: ({ token, usuario }) => iniciarSesion(token, usuario),
  })
}

export function useSesion() {
  const token = useAuthStore((s) => s.token)
  return useQuery({
    queryKey: ['auth', 'yo'],
    queryFn: obtenerYo,
    enabled: !!token,
  })
}
```

## Store de UI

```ts
// src/compartido/ui/store.ts — SIN persist: es estado efímero
import { create } from 'zustand'
import type { Ingrediente } from '@/caracteristicas/ingredientes/api'

// Unión discriminada: un solo modal, cuatro modos, cero booleanos sueltos
export type EstadoModal =
  | { tipo: null }
  | { tipo: 'ingrediente'; ingrediente?: Ingrediente } // sin ingrediente = crear
  | { tipo: 'ajuste'; ingrediente: Ingrediente }
  | { tipo: 'merma'; ingrediente: Ingrediente }
  | { tipo: 'venta' }

export type TonoToast = 'exito' | 'peligro'

interface UiState {
  modal: EstadoModal
  toast: { mensaje: string; tono: TonoToast } | null
  abrirModal: (m: Exclude<EstadoModal, { tipo: null }>) => void
  cerrarModal: () => void
  mostrarToast: (mensaje: string, tono?: TonoToast) => void
  ocultarToast: () => void
}

export const useUiStore = create<UiState>()((set) => ({
  modal: { tipo: null },
  toast: null,
  abrirModal: (modal) => set({ modal }),
  cerrarModal: () => set({ modal: { tipo: null } }),
  mostrarToast: (mensaje, tono = 'exito') => set({ toast: { mensaje, tono } }),
  ocultarToast: () => set({ toast: null }),
}))
```

El componente `<Toast />` se autodescarta con un `useEffect` +
`setTimeout(ocultarToast, 2500)` cuando `toast` cambia.

## Providers, router y main

```tsx
// src/app/providers.tsx
import { QueryClient, QueryClientProvider } from '@tanstack/react-query'
import type { ReactNode } from 'react'
import { ApiError } from '@/compartido/api/cliente'

const queryClient = new QueryClient({
  defaultOptions: {
    queries: {
      staleTime: 30_000,
      // los 4xx son del cliente: reintentarlos no los arregla
      retry: (fallos, error) => {
        if (error instanceof ApiError && error.status < 500) return false
        return fallos < 2
      },
    },
  },
})

export function Providers({ children }: { children: ReactNode }) {
  return (
    <QueryClientProvider client={queryClient}>{children}</QueryClientProvider>
  )
}
```

```tsx
// src/app/router.tsx
import { createBrowserRouter, Navigate, Outlet } from 'react-router'
import { useAuthStore } from '@/caracteristicas/auth/store'
import { PaginaLogin } from '@/caracteristicas/auth/componentes/PaginaLogin'
import { Panel } from '@/caracteristicas/ingredientes/componentes/Panel'

function RutaProtegida() {
  const token = useAuthStore((s) => s.token)
  return token ? <Outlet /> : <Navigate to="/login" replace />
}

export const router = createBrowserRouter([
  { path: '/login', element: <PaginaLogin /> },
  {
    element: <RutaProtegida />, // el modal y el toast se montan aquí
    children: [{ path: '/', element: <Panel /> }],
  },
])
```

```tsx
// src/main.tsx
import { StrictMode } from 'react'
import { createRoot } from 'react-dom/client'
import { RouterProvider } from 'react-router/dom' // ojo: subpath /dom en v7
import { Providers } from './app/providers'
import { router } from './app/router'
import './index.css'

createRoot(document.getElementById('root')!).render(
  <StrictMode>
    <Providers>
      <RouterProvider router={router} />
    </Providers>
  </StrictMode>,
)
```

## Característica ingredientes

```ts
// src/caracteristicas/ingredientes/api.ts
import { api } from '@/compartido/api/cliente'

export interface Ingrediente {
  id: string
  nombre: string
  categoria: string
  stock: number
  minimo: number
  unidad: string        // 'kg' | 'g' | 'l' | 'pza' | …
  costoUnitario: number
}

export type IngredienteNuevo = Omit<Ingrediente, 'id'>

export const listarIngredientes = (busqueda = '', categoria = '') =>
  api<Ingrediente[]>(
    `/ingredientes?busqueda=${encodeURIComponent(busqueda)}&categoria=${encodeURIComponent(categoria)}`,
  )

export const crearIngrediente = (datos: IngredienteNuevo) =>
  api<Ingrediente>('/ingredientes', {
    method: 'POST',
    body: JSON.stringify(datos),
  })

export const editarIngrediente = (id: string, datos: Partial<IngredienteNuevo>) =>
  api<Ingrediente>(`/ingredientes/${id}`, {
    method: 'PATCH',
    body: JSON.stringify(datos),
  })

export const eliminarIngrediente = (id: string) =>
  api<null>(`/ingredientes/${id}`, { method: 'DELETE' })

export const ajustarStock = (id: string, stock: number) =>
  api<Ingrediente>(`/ingredientes/${id}/ajustar`, {
    method: 'POST',
    body: JSON.stringify({ stock }),
  })

export const registrarMerma = (
  id: string,
  datos: { cantidad: number; motivo: string },
) =>
  api<Ingrediente>(`/ingredientes/${id}/mermas`, {
    method: 'POST',
    body: JSON.stringify(datos),
  })
```

```ts
// src/caracteristicas/ingredientes/derivados.ts — funciones puras, nunca estado
import type { Ingrediente } from './api'

export type EstadoStock = 'en_stock' | 'bajo' | 'agotado'

export const estadoDe = (i: Ingrediente): EstadoStock =>
  i.stock === 0 ? 'agotado' : i.stock < i.minimo ? 'bajo' : 'en_stock'

export const valorDe = (i: Ingrediente) => i.stock * i.costoUnitario

/** Barra llena cuando hay el doble del mínimo; el diseño la usa así. */
export const porcentajeBarraDe = (i: Ingrediente) =>
  i.minimo === 0 ? 1 : Math.min(i.stock / (i.minimo * 2), 1)
```

```ts
// src/caracteristicas/ingredientes/hooks.ts
import { useMutation, useQuery, useQueryClient } from '@tanstack/react-query'
import {
  ajustarStock, crearIngrediente, editarIngrediente,
  eliminarIngrediente, listarIngredientes, registrarMerma,
  type IngredienteNuevo,
} from './api'
import { useUiStore } from '@/compartido/ui/store'

export function useIngredientes(busqueda?: string, categoria?: string) {
  return useQuery({
    queryKey: ['ingredientes', busqueda ?? '', categoria ?? ''],
    queryFn: () => listarIngredientes(busqueda, categoria),
  })
}

/** Toda mutación de stock invalida ingredientes Y estadísticas (regla 3). */
function useMutacionDeStock<TArgs>(
  fn: (args: TArgs) => Promise<unknown>,
  mensajeExito: string,
) {
  const qc = useQueryClient()
  const { cerrarModal, mostrarToast } = useUiStore()
  return useMutation({
    mutationFn: fn,
    onSuccess: () => {
      qc.invalidateQueries({ queryKey: ['ingredientes'] })
      qc.invalidateQueries({ queryKey: ['estadisticas'] })
      cerrarModal()
      mostrarToast(mensajeExito)
    },
  })
}

export const useCrearIngrediente = () =>
  useMutacionDeStock(
    (d: IngredienteNuevo) => crearIngrediente(d),
    'Ingrediente agregado 🍓',
  )

export const useEditarIngrediente = () =>
  useMutacionDeStock(
    (a: { id: string; datos: Partial<IngredienteNuevo> }) =>
      editarIngrediente(a.id, a.datos),
    'Cambios guardados',
  )

export const useEliminarIngrediente = () =>
  useMutacionDeStock((id: string) => eliminarIngrediente(id), 'Ingrediente eliminado')

export const useAjustarStock = () =>
  useMutacionDeStock(
    (a: { id: string; stock: number }) => ajustarStock(a.id, a.stock),
    'Stock ajustado',
  )

export const useRegistrarMerma = () =>
  useMutacionDeStock(
    (a: { id: string; cantidad: number; motivo: string }) =>
      registrarMerma(a.id, { cantidad: a.cantidad, motivo: a.motivo }),
    'Merma registrada',
  )
```

## Ventas y estadísticas

```ts
// src/caracteristicas/ventas/api.ts
import { api } from '@/compartido/api/cliente'

export type Tamano = 'chica' | 'mediana' | 'grande'

export interface VentaNueva {
  tamano: Tamano
  cantidad: number
}

export interface DescuentoInventario {
  ingrediente: string
  cantidad: number
  unidad: string
}

export interface VentaRegistrada {
  id: string
  total: number
  descuentos: DescuentoInventario[]
}

export const registrarVenta = (datos: VentaNueva) =>
  api<VentaRegistrada>('/ventas', {
    method: 'POST',
    body: JSON.stringify(datos),
  })
```

```ts
// src/caracteristicas/estadisticas/api.ts
import { api } from '@/compartido/api/cliente'

export interface Estadisticas {
  valorInventario: number
  ventasHoy: number
  pizzasHoy: number
  alertas: number
  ingredienteEstrella: { nombre: string; uso: string } | null
  ventasSemana: { dia: string; total: number }[]
  masUsados: { nombre: string; consumo: number; unidad: string }[]
}

export const obtenerEstadisticas = () => api<Estadisticas>('/estadisticas')
```

```ts
// src/caracteristicas/estadisticas/hooks.ts
import { useQuery } from '@tanstack/react-query'
import { obtenerEstadisticas } from './api'

export const useEstadisticas = () =>
  useQuery({ queryKey: ['estadisticas'], queryFn: obtenerEstadisticas })
```

```ts
// src/caracteristicas/ventas/hooks.ts
import { useMutation, useQueryClient } from '@tanstack/react-query'
import { registrarVenta } from './api'
import { useUiStore } from '@/compartido/ui/store'

export function useRegistrarVenta() {
  const qc = useQueryClient()
  const { cerrarModal, mostrarToast } = useUiStore()
  return useMutation({
    mutationFn: registrarVenta,
    onSuccess: (venta) => {
      // La venta descuenta stock: tabla, KPIs, alertas y barras cambian
      qc.invalidateQueries({ queryKey: ['ingredientes'] })
      qc.invalidateQueries({ queryKey: ['estadisticas'] })
      cerrarModal()
      mostrarToast(`Venta registrada · $${venta.total}`)
    },
  })
}
```

Los componentes (Panel, tabla, KPIs, modal, toast) consumen SOLO estos
hooks y el store de UI; maquetarlos siguiendo `references/diseno.md`.
