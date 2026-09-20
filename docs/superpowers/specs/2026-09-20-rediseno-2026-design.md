# Rediseño 2026 — oriolortega.com

Fecha: 2026-09-20
Rama: `redesign/2026`
Referencia de diseño: `design_handoff_web_oriol/` (`Home.dc.html`, `Branding.dc.html`, `Propuesta grafica.dc.html`)

## Alcance

Rediseño completo con identidad de marca nueva: Home, Trabajos (índice + 8 categorías),
Proyecto individual (nuevo), Sobre mí, Mundo (nuevo) y Contacto, en ES / CA / EN.
Los datos de proyectos, categorías y localizaciones pasan de estar escritos a mano en
cada página a colecciones de contenido de Astro.

## Restricciones de trabajo

Todo el trabajo se queda en desarrollo hasta que el cliente dé el OK explícito.

- Nunca `git push` a `main`. Nunca desplegar.
- Revisión en local con `npm run dev`.
- Las páginas antiguas no se borran: conviven con las nuevas en la rama.

Estado de despliegue comprobado el 2026-09-20:

| Comprobación | Resultado |
| --- | --- |
| `.github/workflows/` | No existe |
| `vercel.json` / `netlify.toml` | No existen |
| Proyecto Vercel `oriol-ortega` | Conectado a GitHub `naiik21/web-oriol`; producción (`oriolortega.com`) atada solo a `main` |
| Preview deployments | Protegidos por SSO de Vercel (`prod_deployment_urls_and_all_previews`) |

Mientras no haya `push`, ningún build se dispara. No hace falta modificar la
configuración de Vercel.

## Decisiones tomadas

1. **Vídeos**: se migran de iframes de Google Drive a `.webm` local. El diseño pide
   `autoplay muted loop playsinline` + `poster` + arranque en hover, imposible con un
   iframe de Drive. Hasta que lleguen los archivos definitivos se usan como placeholder
   los `.webm` que ya hay en `public/`.
2. **Educación**: queda fuera. Solo las 8 categorías del manual. La página antigua
   `educacion.astro` se conserva, pero no entra en la colección ni en las listas nuevas.
3. **Rutas**: categorías en `/trabajos/[categoria]`, proyecto individual en
   `/proyecto/[slug]`. Evita la colisión entre `[slug]` y `[categoria]` que tendría el
   `/trabajos/[slug]` del manual, y permite que un proyecto pertenezca a varias categorías.
4. **Convivencia**: las páginas antiguas se mueven con `git mv` a `src/pages/old/`.
   No se borra nada, la historia queda intacta y las páginas nuevas ocupan ya sus rutas
   finales.

## Correcciones al manual de diseño

Tres puntos del handoff no se pueden aplicar tal cual.

### Contraste de `#7D7A6B`

Sobre el fondo `#16150F` da **4.24:1**, por debajo del 4.5:1 de WCAG AA para texto
pequeño. El manual lo usa a 10px en los enlaces de la nav, la barra de datos y el pie.
La propia tabla de tokens se contradice: asigna `#7D7A6B` a «filetes y datos de baja
jerarquía» y `#A8A396` a «etiquetas mono».

**Resolución**: `#7D7A6B` solo para filetes de 1px y bordes. El texto mono pequeño va en
`#A8A396` (7.27:1).

### Contraste de negro sobre oliva

`#16150F` sobre `#6B6F4F` da **3.49:1**. Suficiente para texto grande (el H2
«¿Lo grabamos?», que solo necesita 3:1), insuficiente para el botón oliva macizo con
mono 700 a 11px.

**Resolución**: los botones y cualquier texto pequeño sobre oliva usan `#8E9268` de
fondo (5.77:1 con texto `#16150F`). El bloque de cierre a sangre mantiene `#6B6F4F`
porque su único texto es el H2 grande.

### Proporción de la cápsula

El manual fija 5:8 (1.600) pero el prototipo usa 132×216 (1.636), 52×85 (1.635),
32×52 (1.625) y 20×32 (1.600).

**Resolución**: se usa 5:8 exacto, que es la regla normativa del manual.

### Nota sobre los assets

El manual afirma que los `.webm` «están en el deploy, no en el repo». Es incorrecto:
están en `public/gifs-home/`, `public/gifs-trabajos/`, `public/portadas-trabajos/` y
`public/sobre-mi/`, y están trackeados en git.

## Sistema de diseño

### Tokens

`tailwind.config.mjs` hoy solo tiene los keyframes del marquee; no hay ni un color ni una
fuente en el tema. Todos los valores del sitio actual son arbitrarios (`bg-[#0D0D0D]`) o
variables CSS en el `<style is:global>` de `Layout.astro`. El rediseño los promueve a
tokens reales de Tailwind.

**Color**

| Token Tailwind | Hex | Uso |
| --- | --- | --- |
| `negro` | `#16150F` | Fondo general |
| `superficie` | `#201E16` | Tarjetas, huecos de vídeo |
| `filete` | `#2C2A20` | Bordes y separadores de 1px |
| `borde` | `#3A382C` | Bordes de píldoras sobre superficie |
| `crudo` | `#EDE9DF` | Texto principal |
| `oliva` | `#6B6F4F` | Bloques macizos, hover de lista |
| `oliva-claro` | `#8E9268` | Enlaces, «rtega», botones, datos destacados |
| `gris-texto` | `#A8A396` | Párrafos secundarios y **todo el texto mono pequeño** |
| `gris-dato` | `#7D7A6B` | **Solo filetes y bordes**, nunca texto |
| `arena` | `#C9C2AF` | Solo sobre fondo crudo (papelería) |
| `oliva-oscuro` | `#5A5E40` | Solo sobre fondo crudo (papelería) |

Reglas duras: un solo acento, sin degradados, sin sombras, radio 0 en toda la web salvo
la cápsula del logo y las palas.

**Tipografía**, autoalojada con `@font-face` y `font-display: swap`:

- `Baloo 2` 800 — solo el logotipo. Subseteada a los 8 glifos que usa (`r i o l t e g a`),
  ~3 KB en lugar de ~80 KB.
- `Archivo` 400 / 600 / 800 — todo lo demás. Cuerpo 16–18px, máximo 62 caracteres por línea.
- `JetBrains Mono` 400 / 500 — capa de datos. Siempre en caja alta, 9.5–12px,
  `letter-spacing` .14em–.24em.

**Escala de titulares** (la de `Home.dc.html`), como utilidades de Tailwind:

| Utilidad | `font-size` | `line-height` | `letter-spacing` |
| --- | --- | --- | --- |
| `text-h1-hero` | `clamp(40px, 9vw, 120px)` | .9 | -.045em |
| `text-h2-seccion` | `clamp(24px, 3.4vw, 44px)` | 1 | -.035em |
| `text-h2-bloque` | `clamp(26px, 4vw, 56px)` | 1 | -.04em |
| `text-h3-tarjeta` | `clamp(18px, 1.6vw, 24px)` | 1.15 | -.03em |
| `text-cierre` | `clamp(30px, 6vw, 84px)` | .92 | -.045em |

**Espaciado**: ancho máximo 1600px centrado, gutter `clamp(16px, 3vw, 40px)`,
separación entre secciones `clamp(48px, 7vw, 104px)`, gap de rejillas
`clamp(14px, 2vw, 26px)`.

### El logo

Geometría derivada del CSS de `Branding.dc.html` y normalizada a un viewBox de ancho 100.
En el prototipo las palas arrancan en `translateX(33px)` sobre una cápsula de 132 de
ancho: 33/132 = 25%, es decir, exactamente el borde del contraojo.

```
cápsula     rect 0,0 100×160 rx=50        5:8, radio = ½ del ancho
contraojo   circle 50,80 r=25             50% del ancho
palas       3 × rect h=12 rx=6            12% del ancho, puntas redondas
            desde r=25 hasta r=105, a 0° / 120° / 240° sobre el centro
clip        palas dentro de <clipPath> con la forma de la cápsula
giro        −15° sobre el grupo entero
viewBox     138.0 × 180.4                 bbox girado: 100·cos15+160·sin15 × 100·sin15+160·cos15
```

`src/components/Logo.astro`:

- `variant="lockup" | "capsula" | "simple"`
- `tinta="oliva" | "crudo" | "oscuro"`
- ancho de cápsula en px; por debajo de 20px cierra las palas automáticamente
  (pasa a `simple`), como exige el manual.

El texto del lockup («riol» / «rtega») se compone con **HTML real** junto al SVG, no con
`<text>` dentro del SVG: así queda nítido a cualquier tamaño, es seleccionable y
accesible, y usa la Baloo 2 autoalojada. «rtega» al 64% del cuerpo de «riol», ambas
líneas alineadas al pie de la cápsula, separación cápsula–texto ⅕ del ancho, texto
siempre a plomo.

Entregables en `public/`: `logo-capsula.svg`, `logo-capsula-simple.svg`, `favicon.svg`,
`favicon.ico`. Son geometría pura, sin dependencia de fuentes. El
`logo-oriol-ortega.svg` con el lockup completo requiere vectorizar el texto a paths
(un SVG suelto no puede depender de una fuente instalada); se genera con un script
puntual solo cuando haga falta para papelería u og-image, no para la web.

## Arquitectura

### Colecciones de contenido

```
src/content.config.ts
src/content/
  projects/{es,ca,en}/*.md   título, cliente, año, lugar, rol, duración, portada,
                             categorías[], vídeo principal, verticales[], stills[],
                             destacado, orden
  categories/*.yml           slug, etiqueta {es,ca,en}, portada, orden
  locations/*.yml            ciudad, país, x/y en el SVG del mapa, nº de proyectos
  site/*.yml                 contacto, equipo, stats de la barra de datos
```

`projects` va en carpetas por idioma porque lleva prosa. `categories` y `locations` son
un único archivo por entrada con las etiquetas traducidas, porque su contenido es neutro
(portada, coordenadas) con una etiqueta corta. Un helper resuelve el idioma con
**fallback a ES** cuando falta la traducción, que hoy es el caso de las tres pantallas.

Los vídeos se modelan como rutas a `.webm` locales en `public/`, siempre con `poster`.

### Rutas

ES sin prefijo, CA y EN con prefijo:

```
/                        Home
/trabajos                índice de las 8 categorías          (hoy /works)
/trabajos/[categoria]    Eventos, Bodas, Restauración…       (hoy /eventos, /bodas…)
/proyecto/[slug]         proyecto individual                 (nuevo)
/sobre-mi                                                    (hoy /aboutMe)
/mundo                   nuevo
/contacto                nuevo
```

Las páginas antiguas se mueven a `src/pages/old/` y quedan accesibles en `/old/...`.

### i18n

```js
// astro.config.mjs
i18n: {
  defaultLocale: 'es',
  locales: ['es', 'ca', 'en'],
  routing: { prefixDefaultLocale: false }   // → /, /ca/, /en/
}
```

Un solo árbol de páginas con parámetro rest: `src/pages/[...lang]/trabajos/index.astro`
genera `/trabajos`, `/ca/trabajos` y `/en/trabajos` desde un único archivo, con
`getStaticPaths` devolviendo `lang: undefined | 'ca' | 'en'`. Evita triplicar las páginas.

Los strings de interfaz viven en `src/i18n/ui.ts`. El selector de idioma usa
`getRelativeLocaleUrl` con el path actual, de modo que mantiene la página al cambiar de
idioma. Los slugs de ruta se quedan en castellano para los tres idiomas; traducirlos es
posible después pero multiplica los redirects.

### Componentes

El repo tiene hoy `Layout.astro` y `LayoutWorks.astro` casi duplicados (fuentes,
variables CSS, script de scroll, widget de WhatsApp). Se consolidan en un layout único
parametrizado. `NavbarMenu.astro` ya resuelve el sticky con `backdrop-blur`, que es el
patrón que pide el diseño nuevo, pero sus enlaces están escritos a mano: pasa a
alimentarse de la tabla de rutas i18n.

Las nueve componentes por categoría (`Eventos6`, `Bodas5`, `Bodas51`, `Educacion7`,
`General1`–`General5`) con props literales `video1…video4` colapsan en un único
componente de rejilla alimentado por la colección. `WorkItem.astro` ya tiene casi la
forma de tarjeta que pide el diseño (`title` + vídeo de portada + enlace); se reescribe
para leer de la colección y para que su script de hover quede acotado a la instancia en
lugar de consultar `document.querySelectorAll('h4')` global.

`MagicUI/Marquee.tsx` se reutiliza para la cinta de logos si encaja con el
`prefers-reduced-motion` que exige el diseño.

### Estado e interacción

Poco estado, y todo local:

- vídeo en hover (escritorio) o `IntersectionObserver` (móvil) por tarjeta, con pausa al
  salir de pantalla
- filtro de sitio activo en Mundo — SVG con puntos posicionados, sin librería de mapas
- idioma actual: es la ruta, no estado de cliente
- menú móvil abierto / cerrado

Hoy hay tres implementaciones independientes de hover/IntersectionObserver
(`index.astro`, `WorkItem.astro`, `WorksSlider.astro`); se unifican en una sola utilidad.

### Accesibilidad

`alt` en todas las imágenes, foco visible con outline en `#8E9268`, objetivos táctiles
≥ 44px, contraste según las correcciones de arriba, y marquee detenido con
`prefers-reduced-motion: reduce`.

## Orden de implementación

**Bloque 1 — sistema base**

1. Tokens en `tailwind.config.mjs`: colores, fuentes, escala de titulares, gutter
2. Fuentes autoalojadas: Archivo, JetBrains Mono y Baloo 2 subseteada
3. `Logo.astro` + SVGs de `public/` + favicons
4. Layout único + configuración i18n + `src/i18n/ui.ts`
5. Nav sticky con selector de idioma + Footer

**Bloque 2 — Home**, sección a sección, con los datos ya saliendo de las colecciones:
nav, hero, barra de datos, últimos proyectos, lista de categorías, marquee de clientes,
sobre mí, mundo, instagram, contacto y pie.

**Parada de revisión.** El cliente revisa con `npm run dev` antes de continuar.

**Bloque 3 — resto de pantallas**: `/trabajos` + las 8 categorías, proyecto individual,
Sobre mí, Mundo, Contacto. Retirada de las páginas antiguas solo tras la aprobación.

## Contenido pendiente del cliente

Bloquean el Bloque 2:

1. El reel del hero de la Home
2. Los proyectos de «Últimos proyectos» con su ficha (cliente, año, lugar, rol, duración)

Pueden ir con placeholder:

3. Ciudades y países con el número de proyectos de cada uno, para Mundo
4. Los recuentos reales de cada categoría
5. Textos de Sobre mí y la lista de equipo real
6. Traducciones a catalán e inglés
7. Vídeos y stills de cada proyecto
8. Fuente de los posts de Instagram: API o un JSON que el cliente actualice
