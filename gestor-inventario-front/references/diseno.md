# Sistema de diseño — Gestor de Inventario (tema pastel fresa)

Extraído del HTML de referencia (`design-source/`). Personalidad: **kawaii
pastel** — rosa fresa como primario, menta como secundario, amarillo
mantequilla de acento, superficies rubor, tinta ciruela (nunca negro puro),
esquinas MUY redondeadas y sombras rosadas tipo almohada. Logo: "T ♡
Inventario".

Nota de trazabilidad: el HTML original nombra las rampas `tomato/basil/
crust/cream/char` (herencia de un tema previo) pero sus VALORES son los
pasteles de abajo. Aquí se renombran en español según su color real:
`tomato→fresa`, `basil→menta`, `crust→mantequilla`, `cream→rubor`,
`char→ciruela`. Si comparas contra el HTML, usa ese mapeo.

## Tipografías

Google Fonts, al inicio de `src/index.css` (antes del `@import` de
Tailwind no — el orden correcto es fuentes primero, ver plantilla):

```css
@import url('https://fonts.googleapis.com/css2?family=Mochiy+Pop+One&family=Zen+Maru+Gothic:wght@400;500;700;900&display=swap');
```

- **Display** (títulos, logo, cifras grandes): `Mochiy Pop One` (un solo
  peso, 400 — su trazo grueso ya se ve bold).
- **Texto y UI**: `Zen Maru Gothic` 400/500/700 (900 para énfasis extra).
- **Eyebrows/etiquetas**: Zen Maru Gothic 700, MAYÚSCULAS,
  `letter-spacing: 0.14em`, 11–12px.

## Bloque `@theme` completo (pegar en src/index.css)

```css
@theme {
  /* --- Fresa (primario) --- */
  --color-fresa-050: #FFF2F7;
  --color-fresa-100: #FFE6EF;
  --color-fresa-200: #FFD3E1;
  --color-fresa-400: #FFA6C4;
  --color-fresa-500: #FF8FB1;  /* marca */
  --color-fresa-600: #FB7DA5;
  --color-fresa-700: #E86A94;

  /* --- Menta (secundario / éxito) --- */
  --color-menta-100: #E2F5EE;
  --color-menta-300: #AEE0CF;
  --color-menta-500: #7FCBB0;
  --color-menta-600: #6BBBA0;
  --color-menta-700: #4E9E85;

  /* --- Mantequilla (acento / advertencia) --- */
  --color-mantequilla-100: #FFF3D8;
  --color-mantequilla-300: #FFE0A0;
  --color-mantequilla-500: #FFCB6B;
  --color-mantequilla-600: #F0B84E;

  /* --- Rubor (superficies) --- */
  --color-rubor-050: #FFF5F8;   /* fondo de página */
  --color-rubor-100: #FFEAF1;   /* superficie elevada */
  --color-rubor-200: #FFDCEA;   /* bordes sutiles */
  --color-blanco: #FFFFFF;      /* tarjetas */

  /* --- Ciruela (tinta de texto; nada de negro puro) --- */
  --color-ciruela-150: #F0D8E4;
  --color-ciruela-500: #A78EA0; /* texto tenue */
  --color-ciruela-700: #7A6373; /* texto cuerpo */
  --color-ciruela-900: #5B4453; /* texto fuerte */

  /* --- Semánticos --- */
  --color-primario: var(--color-fresa-500);
  --color-primario-hover: var(--color-fresa-600);
  --color-primario-press: var(--color-fresa-700);
  --color-secundario: var(--color-menta-500);
  --color-peligro: var(--color-fresa-700);
  --color-exito: var(--color-menta-600);
  --color-advertencia: var(--color-mantequilla-600);
  --color-tinta: #6E5566;            /* secciones oscuras */
  --color-borde-fuerte: #FFC7DC;

  /* --- Tipografías --- */
  --font-display: "Mochiy Pop One", "Zen Maru Gothic", system-ui, sans-serif;
  --font-texto: "Zen Maru Gothic", system-ui, sans-serif;

  /* --- Radios (extra redondeado, "cute") --- */
  --radius-sm: 14px;
  --radius-md: 20px;
  --radius-lg: 28px;
  --radius-xl: 36px;
  --radius-pastilla: 999px;

  /* --- Sombras rosadas tipo almohada --- */
  --shadow-sm: 0 2px 10px rgba(255,143,177,0.12);
  --shadow-md: 0 6px 20px rgba(255,143,177,0.16);
  --shadow-lg: 0 16px 38px rgba(255,143,177,0.22);
  --shadow-pop: 0 18px 44px rgba(255,143,177,0.32);

  /* --- Movimiento --- */
  --ease-salida: cubic-bezier(0.22, 0.61, 0.36, 1);
  --ease-resorte: cubic-bezier(0.34, 1.56, 0.64, 1);
}
```

Uso en clases: `bg-rubor-050`, `text-ciruela-900`, `bg-primario`,
`rounded-[--radius-lg]` o `rounded-lg` (v4 mapea `--radius-*`),
`shadow-md`, `font-display`, `font-texto`, `ease-resorte`. Escala de
espaciado: la del diseño es base 4px — coincide con la de Tailwind, no
redefinirla.

## Recetas de componentes (medidas del diseño)

**Header sticky.** `position: sticky; top: 0`, fondo
`rgba(255,245,248,0.82)` con `backdrop-blur`, borde inferior
`rubor-200`. Izquierda: logo display "T ♡ Inventario" (♡ en fresa-400).
Derecha: botón fantasma "Registrar salida" + botón primario "+ Nuevo
ingrediente".

**Botones.** Fuente texto 700, 15px, `padding: 12px 22px`,
`radius-md`. Primario: fondo fresa-500, texto blanco, borde 2px fresa-500;
hover fresa-600. Fantasma: fondo transparente, texto y borde 2px
fresa-500. Peligro (Eliminar): texto/borde fresa-700.

**Tarjeta KPI.** Fondo blanco, borde 1px rubor-200, `radius-lg`,
`shadow-sm`, `padding: 20px`. Eyebrow arriba (etiqueta mayúsculas 11px
ciruela-500); valor grande en display; línea de apoyo 13px ciruela-700.
Cuatro KPIs: Valor del inventario · Ventas de hoy (+ "N pizzas") ·
Alertas de stock (+ "por reabastecer") · Ingrediente estrella (+ uso).

**Insignia de estado** (pastilla): `padding: 4px 11px`,
`radius-pastilla`, 12px peso 600, con puntito. En stock: fondo menta-100,
texto menta-700, borde menta-300. Bajo: mantequilla-100 / mantequilla-600
/ mantequilla-300. Agotado: fresa-100 / fresa-700 / fresa-200.

**Chips de categoría** (filtro sobre la tabla): pastillas; activa = fondo
fresa-500 texto blanco; inactiva = fondo blanco, borde rubor-200, texto
ciruela-700. Categorías del ejemplo: Todas · Lácteos · Vegetales ·
Carnes · Masas · Salsas (adaptar a las reales).

**Tabla de existencias.** Columnas: Ingrediente | Stock | Mínimo |
Estado | Valor | Acciones. Bajo el nombre, barra de nivel: riel
rubor-200 `radius-pastilla` y relleno `porcentajeBarra` en
menta-500/mantequilla-500/fresa-500 según estado. Números en 700.
Acciones como botones texto pequeños: Ajustar · Merma · Editar.

**Panel de alertas** (solo si hay): tarjetas horizontales con fondo según
severidad (mantequilla-100 para bajo, fresa-100 para agotado), nombre +
detalle ("quedan 2 kg · mínimo 5 kg") y botón "Reabastecer" que abre el
modal de ajuste del ingrediente.

**Ventas de la semana.** Tarjeta con gráfico de barras verticales (7
días): barra `radius-sm` arriba, color fresa-500 (día actual en
fresa-600), etiqueta del día abajo y valor encima; total de la semana en
la esquina.

**Más usados esta semana.** Lista de barras horizontales: nombre +
consumo a la derecha; relleno menta-500 sobre riel rubor-100; subtítulo
"Consumo acumulado por ingrediente.".

**Modal multiuso.** Overlay ciruela translúcido; tarjeta blanca
`radius-xl`, `shadow-pop`, máx. ~520px. Cabecera: eyebrow + título
display. Cuatro modos:
1. *Ingrediente* (crear/editar): campos Nombre, Categoría, Stock, Mínimo,
   Unidad, Costo/u; "Guardar"/"Guardar cambios"; en edición, "Eliminar" en
   peligro a la izquierda.
2. *Ajuste*: muestra stock actual y unidad; input del nuevo stock;
   "Guardar ajuste".
3. *Merma*: cantidad + selector de Motivo (caducidad, daño, error de
   conteo, otro); confirmar.
4. *Venta*: opciones de tamaño con foto, nombre y precio (Chica $99 ·
   Mediana $149 · Grande $189 en el ejemplo); stepper de cantidad −/+;
   vista previa "Descuento de inventario" (lista ingrediente→cantidad);
   Total; "Confirmar venta".

**Toast.** Esquina inferior; tarjeta blanca `radius-md` `shadow-lg` con
puntito de color (éxito menta, peligro fresa) + mensaje; se autodescarta
~2.5 s.

## Anatomía de la pantalla Panel (orden vertical)

1. Header sticky (logo + acciones globales)
2. Fila de 4 tarjetas KPI
3. Panel de alertas de stock (condicional)
4. Tarjeta "Existencias": búsqueda ("Buscar ingrediente…") + chips de
   categoría + tabla
5. Fila doble: "Ventas de la semana" (barras) + "Más usados esta semana"
6. Modal y Toast montados en el layout, fuera del flujo

Contenedor: `max-width: 1200px`, `margin: 0 auto`,
`padding: 28px 24px 56px`. Fondo de página rubor-050.

## Mapa bindings del diseño → dónde viven en la app

| En el HTML de referencia | En la app |
|---|---|
| `rows`, `alerts`, `categories`, `weekBars`, `topUsados`, `inventoryValueStr`, `ventasHoyStr`, `alertCountStr`, `starName` | TanStack Query (`useIngredientes`, `useEstadisticas`) + funciones derivadas |
| `search`, `onSearch`, chips activas | estado local del Panel (useState) que alimenta la queryKey |
| `modalOpen`, `modalTitle`, `isIngr/isAjuste/isMerma/isVenta`, `form.*` | store de UI (unión discriminada) + estado local del formulario |
| `hasToast`, `toastMsg`, `toastDot` | store de UI (`mostrarToast`) |
| `onAjustar`, `onMerma`, `onEditar`, `confirmVenta`, `deleteIngr` | mutaciones de Query que al éxito cierran modal + toast + invalidan |
| `row.isLow/isOut`, `row.barPct`, `row.valueStr` | derivados puros (`estadoDe`, `valorDe`, `porcentajeBarraDe`) |
