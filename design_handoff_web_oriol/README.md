# Handoff: Rediseño oriolortega.com

## Overview
Rediseño completo de **oriolortega.com** (repo `naiik21/web-oriol`, Astro 5 + Tailwind + React islands) con identidad de marca nueva. Cubre Home, Trabajos, Proyecto individual, Sobre mí, Mundo (nuevo) y Contacto, en ES / CA / EN.

**Restricción del cliente: todo el trabajo se hace en desarrollo. No desplegar, no hacer push a `main`, no tocar producción hasta que el cliente dé el OK explícito.** Ver "Reglas de trabajo" abajo.

## About the Design Files
Los archivos `.dc.html` de este paquete son **referencias de diseño hechas en HTML** — prototipos que muestran el aspecto y el comportamiento buscados, **no código de producción para copiar tal cual**. Están escritos con estilos inline y un runtime propio (`support.js`) que no tiene nada que ver con el stack del proyecto.

La tarea es **recrear estos diseños en el entorno que ya existe en el repo**: componentes `.astro`, islas React donde haga falta interactividad, y clases Tailwind con los tokens definidos en `tailwind.config.mjs`. Nada de copiar HTML con estilos inline al repo.

Ábrelos en un navegador para verlos. `Propuesta grafica.dc.html` está en modo lienzo: contiene el histórico de exploración por turnos, del 10 (el más reciente, arriba) al 1. **Lo aprobado es el turno 10b para la marca y el turno 3a para la dirección gráfica.** El resto es contexto.

## Fidelity
**Alta fidelidad.** Colores, tipografías, escalas y espaciados son definitivos. `Home.dc.html` y `Branding.dc.html` deben reproducirse fielmente. Los textos son *placeholder* salvo los datos de contacto reales: hay que sustituirlos por contenido real del cliente (ver "Contenido pendiente").

---

## Reglas de trabajo

1. Rama nueva desde `main`: `git checkout -b redesign/2026`. **Todo el trabajo va aquí.**
2. **Nunca** `git push origin main`. **Nunca** desplegar. Si el repo tiene deploy automático por push (Vercel/Netlify/GitHub Pages), comprobar la configuración y asegurarse de que la rama `redesign/2026` **no** dispara build de producción; si lo hace, desactivar el preview deploy o marcarlo como borrador.
3. Si hay workflows en `.github/workflows/`, revisar que no se ejecuten en esta rama.
4. Trabajo local con `npm run dev`. Commits pequeños y descriptivos en castellano o inglés, consistentes con el historial.
5. No borrar las páginas antiguas hasta que las nuevas estén completas y aprobadas: conviven en la rama.
6. Al terminar, dejar la rama lista y avisar. El merge y el despliegue los decide el cliente.

---

## Sistema de diseño

### Design tokens

**Color**
| Token | Hex | Uso |
| --- | --- | --- |
| Negro oliva | `#16150F` | Fondo general de toda la web |
| Superficie | `#201E16` | Tarjetas, huecos de vídeo, bloques secundarios |
| Filete | `#2C2A20` | Bordes y separadores de 1px |
| Borde claro | `#3A382C` | Bordes de píldoras y cajas sobre superficie |
| Crudo | `#EDE9DF` | Texto principal, marca en una tinta |
| Oliva | `#6B6F4F` | Color de marca, bloques macizos, hover de lista |
| Oliva claro | `#8E9268` | Enlaces, «rtega», datos destacados |
| Gris texto | `#A8A396` | Párrafos secundarios, etiquetas mono |
| Gris dato | `#7D7A6B` | Filetes y datos de baja jerarquía |
| Arena | `#C9C2AF` | Solo sobre fondo crudo (papelería) |
| Oliva oscuro | `#5A5E40` | Solo sobre fondo crudo (papelería) |

Reglas duras:
- Oliva `#6B6F4F` **nunca** en texto pequeño sobre negro (no llega a 4.5:1). En texto pequeño y enlaces se usa `#8E9268`.
- Sobre bloque oliva, el texto va en `#16150F` a opacidad plena.
- Un solo acento. Sin degradados, sin sombras.

**Tipografía** (Google Fonts)
- `Baloo 2` 800 — **solo el logotipo**. Nunca en párrafos ni en títulos de página.
- `Archivo` 400 / 600 / 800 — todo lo demás. Titulares en 800 con `letter-spacing: -0.035em … -0.045em`. Cuerpo en 400, 16–18px, máx. 62 caracteres por línea.
- `JetBrains Mono` 400 / 500 — capa de datos: años, clientes, duración, navegación, etiquetas `[01]`, selector de idioma. Siempre en caja alta con `letter-spacing: .14em … .24em`, tamaños 9.5–12px.

**Escala de titulares** (la de `Home.dc.html`, mantenerla)
- H1 hero: `clamp(40px, 9vw, 120px)`, line-height `.9`, tracking `-.045em`, peso 800
- H2 sección: `clamp(24px, 3.4vw, 44px)`, line-height `1`, tracking `-.035em`, peso 800
- H2 bloque: `clamp(26px, 4vw, 56px)`, line-height `1`, tracking `-.04em`
- H3 tarjeta: `clamp(18px, 1.6vw, 24px)`, line-height `1.15`, tracking `-.03em`
- Cierre contacto: `clamp(30px, 6vw, 84px)`, line-height `.92`, tracking `-.045em`

**Espaciado**
- Ancho máximo de contenido: `1600px`, centrado
- Gutter lateral: `clamp(16px, 3vw, 40px)`
- Separación entre secciones: `clamp(48px, 7vw, 104px)` de padding superior
- Gap de rejillas: `clamp(14px, 2vw, 26px)`
- Radio: **0 en toda la web**. El único radio del sistema es el de la cápsula del logo y el `999px` de las palas.

---

## La marca

### Construcción
Una sola **O alargada, acostada −15°**, que hace de inicial de las dos palabras. Dentro, un obturador de tres palas en espacio negativo. Tres formas y nada más: cápsula, pala, contraojo.

- Cápsula: proporción **5 : 8** (ancho : alto), `border-radius` = **½ del ancho**
- Inclinación: **−15° fijos**. No es decorativa: se mantiene en todos los tamaños y aplicaciones. Nunca otro ángulo.
- Contraojo: círculo centrado, **50 % del ancho** de la cápsula
- Tres palas a **120°**, grosor **12 % del ancho**, puntas redondas, arrancan del contraojo y cortan el borde
- Aire mínimo alrededor: **⅓ del ancho** de la cápsula

### El lockup
- «riol» arriba, «rtega» debajo, ambos en Baloo 2 800
- «rtega» al **64 %** del cuerpo de «riol»
- Las dos líneas **alineadas al pie** de la cápsula (`justify-content: flex-end` en una columna de la altura de la cápsula)
- Separación cápsula–texto: **⅕ del ancho** de la cápsula
- El texto va **siempre a plomo**: solo se inclina la O
- «riol» en `#EDE9DF`, «rtega» en `#8E9268` (o las dos en crudo en la versión de una tinta)

### Versiones
Principal (oliva), una tinta (crudo), vertical con el nombre completo en dos líneas, y fondo claro para papelería (cápsula `#16150F`, «riol» `#16150F`, «rtega» `#5A5E40`).

### Tamaños mínimos
- Cápsula 52px — logotipo completo cómodo
- Cápsula 32px — mínimo para el logotipo con texto
- Cápsula 20px — mínimo de la cápsula suelta con palas
- Cápsula 14px o menos — **sin palas**: solo cápsula con contraojo

### Implementación
**Hay que dibujarla como SVG** en el repo, no con divs y `transform` como en el prototipo (eso era para prototipar rápido). Entregables:
- `public/logo-oriol-ortega.svg` — lockup completo
- `public/logo-capsula.svg` — cápsula suelta con palas
- `public/logo-capsula-simple.svg` — cápsula con contraojo, sin palas (favicon 16)
- `public/favicon.svg` + `favicon.ico`
- Componente `src/components/Logo.astro` con prop `variant="lockup" | "capsula" | "simple"` y `tinta="oliva" | "crudo" | "oscuro"`

El obturador se puede derivar de las medidas de arriba con tres `<rect rx>` rotados 120° dentro de un `<clipPath>` con la forma de la cápsula, más un `<circle>` central. La geometría exacta está en `Branding.dc.html`, sección `[02] CONSTRUCCIÓN`.

---

## Pantallas

### 1. Home (`src/pages/index.astro`)
Referencia: `Home.dc.html`. De arriba abajo:

**Nav** — `position: sticky; top: 0; z-index: 40`. Fondo `rgba(22,21,15,.82)` + `backdrop-filter: blur(14px)`, borde inferior 1px `#2C2A20`. Padding `14px clamp(16px,3vw,40px)`. Logo lockup a la izquierda (cápsula 26×42, «riol» 22px, «rtega» 14px). A la derecha, enlaces en JetBrains Mono 500 10px, tracking `.2em`, caja alta: TRABAJOS (crudo, activo) · SOBRE MÍ · MUNDO · CONTACTO (`#7D7A6B`), y el selector ES / CA / EN separado por un filete vertical, con el idioma activo en `#8E9268`.

**Hero** — `min-height: min(84vh, 760px)`, fondo `#201E16`, borde inferior. Vídeo reel a pantalla completa en bucle, silenciado, autoplay, `object-fit: cover`. Encima, centrado, el botón de play (triángulo crudo) y la etiqueta `REEL 2026 · 00:48` en mono. El H1 («Historias que se miran dos veces», dos líneas) va anclado abajo a la izquierda, dentro del gutter. **El logo no tapa el vídeo** — eso era el problema de la web antigua.

**Barra de datos** — fila horizontal con borde inferior, mono 10px tracking `.14em`, color `#7D7A6B` con los valores en crudo: `BASE: BARCELONA` · `DESDE: 2019` · `PROYECTOS: 140+` · `PAÍSES: 08`, y a la derecha, en `#8E9268`, `DISPONIBLE PARA 2026 →`. Con `flex-wrap`.

**Últimos proyectos** — cabecera de sección: H2 a la izquierda, `[2025 — 2026]` en mono a la derecha, borde inferior 1px. Rejilla `repeat(auto-fit, minmax(260px, 1fr))`. Cada tarjeta: vídeo en `aspect-ratio: 4/5` (fondo `#201E16`, borde `#2C2A20`), debajo una fila mono con `CLIENTE` y `[AÑO]`, y el título en Archivo 800. Hover: el vídeo arranca; el título pasa a `#8E9268`.

**Trabajos** — cabecera igual, con `[08 CATEGORÍAS]`. Las categorías son **una lista vertical, no un carrusel**: cada fila es un enlace con el nombre en Archivo 800 `clamp(22px,3.6vw,52px)` a la izquierda y el recuento `[24]` en mono a la derecha, separadas por filete 1px. Hover: fondo `#6B6F4F`, texto `#16150F`, padding lateral de 4px a 16px. Las ocho categorías actuales del repo: Eventos, Bodas, Restauración, Corporativos y marcas, Deportes, Moda, Alimentación, Cortometraje.

**Marquee de clientes** — etiqueta `CONFÍAN EN MÍ` en mono, y una cinta con los logos de `public/logos-trabajos/` a 88×88, `object-fit: contain`, `opacity: .72`, gap `clamp(40px,6vw,96px)`, entre dos filetes horizontales. Animación lineal infinita de 44s con el set duplicado (`transform: translateX(0 → -50%)`). El segundo set con `aria-hidden="true"`. Respetar `prefers-reduced-motion`. En el repo ya existe `MagicUI/Marquee.tsx` — reutilizarlo si encaja.

**Sobre mí** — dos columnas `repeat(auto-fit, minmax(280px,1fr))`. Izquierda: la foto de `public/sobre-mi/` en `aspect-ratio: 4/5`, `object-fit: cover`, `filter: grayscale(1) contrast(1.05)`. Derecha: etiqueta `[SOBRE MÍ]`, H2 en dos líneas, un párrafo corto, una rejilla de cuatro fichas de equipo (etiqueta mono + valor en Archivo 800 17px, separadas por filetes de 1px sobre fondo `#2C2A20`), y un botón oliva macizo con texto `#16150F` en mono 700 11px tracking `.18em`.

**Mundo** — cabecera con `[08 PAÍSES · 21 CIUDADES]`. Dos columnas: mapa a la izquierda en `aspect-ratio: 16/10`, lista de sitios a la derecha (nombre en Archivo 600, recuento en mono, filete entre filas). Click en un punto del mapa filtra los proyectos de ese sitio. Ver "Contenido pendiente" — el mapa necesita datos reales.

**Instagram** — cabecera con enlace `@ORIOLORTEGA →` en `#8E9268`. Rejilla `repeat(auto-fit, minmax(150px,1fr))`, gap 8px, celdas cuadradas. Conectar con la API o, más simple, un JSON de posts que el cliente actualice.

**Contacto** — bloque a sangre en oliva `#6B6F4F` con texto `#16150F`. H2 «¿Lo grabamos?» a la izquierda, `max-width: 16ch`. A la derecha, los datos de contacto dentro de **un bloque negro `#16150F` con enlaces en crudo** (en oliva sobre oliva no hay contraste): `oriolortega@me.com`, `+34 606 954 802 · WhatsApp`, Instagram, LinkedIn.

**Pie** — logo lockup, `ORIOL ORTEGA © 2026 · BARCELONA`, selector de idioma. Todo en mono 10px `#7D7A6B`, `flex-wrap`, `justify-content: space-between`.

### 2. Trabajos — índice (`src/pages/works.astro`)
Misma cabecera de sección y la misma lista de categorías de la home, a pantalla completa. Cada categoría lleva a su página. Las ocho páginas de categoría del repo se mantienen, reestilizadas: rejilla de proyectos con el patrón de tarjeta de «Últimos proyectos».

### 3. Proyecto individual (nuevo)
No existe en el repo. Ruta `src/pages/trabajos/[slug].astro` con colección de contenido.

Estructura (wireframe `1e` en `Propuesta grafica.dc.html`):
- Barra superior: `← trabajos` a la izquierda, `03 / 14` a la derecha, en mono
- Título del proyecto en Archivo 800, dos líneas
- Ficha técnica en una fila entre dos filetes: CLIENTE · AÑO · LUGAR · ROL · DURACIÓN, en mono
- Vídeo principal 16:9 a sangre
- Dos párrafos secos (qué era, qué se hizo) junto a un still
- Dos vídeos verticales en rejilla de dos columnas
- Banda de stills a todo ancho
- Pie de navegación: `← anterior` / `siguiente →` sobre filete

### 4. Sobre mí (`src/pages/aboutMe.astro`)
Versión larga del bloque de la home: foto de portada, texto en primera persona, la rejilla de equipo completa, y la lista de clientes.

### 5. Contacto
Los datos de contacto más un formulario corto: nombre · qué necesitas · fecha. Mismo bloque oliva de cierre.

---

## Interacciones y comportamiento

- **Vídeos**: `autoplay muted loop playsinline preload="metadata"` y `poster` siempre. Formato `.webm` local como hasta ahora, en `public/`. Los vídeos de tarjeta arrancan en hover (escritorio) y con `IntersectionObserver` al entrar en pantalla (móvil). Pausarlos al salir de pantalla.
- **Hover de categorías**: fondo oliva + texto negro, transición 150ms `ease-out` en `background-color` y `color`. Nada de transiciones de layout.
- **Marquee**: 44s lineal infinito. Se detiene con `prefers-reduced-motion: reduce`.
- **Nav sticky**: `backdrop-filter: blur(14px)`. Sin cambio de altura al hacer scroll.
- **Mapa**: click en un punto filtra la lista de proyectos de ese sitio. Sin librería de mapas pesada si se puede evitar — un SVG con los puntos posicionados va sobrado.
- **Idioma**: rutas `/`, `/ca/`, `/en/` con i18n de Astro. El selector mantiene la página actual al cambiar de idioma.
- **Responsive**: todo fluido con `clamp()` y `auto-fit`. Sin anchos fijos. Sin `nowrap` en cajas con texto. Objetivos táctiles ≥ 44px.
- **Accesibilidad**: `alt` en todas las imágenes; foco visible con outline en oliva claro; contraste según las reglas de color de arriba.

## Estado
Poco estado. Lo que hay:
- Vídeo en hover / en pantalla por tarjeta
- Filtro de sitio activo en la página de Mundo
- Idioma actual (ruta, no estado de cliente)
- Menú móvil abierto / cerrado

Los datos de proyectos, categorías y localizaciones deben salir de **colecciones de contenido de Astro** (`src/content/`), no estar escritos a mano en cada página como ahora.

## Assets
- `public/logos-trabajos/*.webp` — logos de clientes, ya en el repo
- `public/sobre-mi/foto-portada-horizontal.webp` — retrato, ya en el repo
- `public/o-logo.webp` — **logo antiguo, se retira**
- Vídeos `.webm` — están en el deploy, no en el repo; el cliente los tiene
- Fuentes: Google Fonts (Archivo, Baloo 2, JetBrains Mono). Autoalojarlas con `@font-face` y `font-display: swap` es preferible a cargarlas del CDN.

## Contenido pendiente (pedírselo al cliente)
1. Lista real de ciudades y países con el número de proyectos de cada uno, para la página de Mundo
2. Los proyectos que van en «Últimos proyectos» y su ficha técnica (cliente, año, lugar, rol, duración)
3. Los recuentos reales de cada categoría (los del prototipo son inventados)
4. Textos de Sobre mí y la lista de equipo real
5. Traducciones a catalán e inglés
6. Vídeos y stills de cada proyecto

## Archivos de este paquete
- `Home.dc.html` — la home, alta fidelidad. **La referencia principal.**
- `Branding.dc.html` — manual de identidad: construcción del logo con medidas, versiones, tamaños mínimos, color, tipografía, aplicaciones
- `Propuesta grafica.dc.html` — histórico de exploración en modo lienzo. Turno 10 arriba (marca aprobada: `10b`), turno 3 abajo (dirección gráfica aprobada: `3a`). Incluye los wireframes de estructura en el turno 1 (`1d`, `1e`, `1f`).
- `support.js` — runtime de los prototipos. **No se lleva al repo**, solo hace que los `.dc.html` se abran en el navegador.
- `public/` — los dos assets que usan los prototipos

Para verlos: abrir los `.dc.html` en un navegador, con la carpeta completa (necesitan `support.js` al lado).
