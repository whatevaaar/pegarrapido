# Handoff — Pegarrápido

_Última actualización: 2026-12-14_

## Qué es
Micro-app que **caza y limpia caracteres fantasma invisibles** (zero-width, nbsp,
soft hyphen, comillas curvas, guiones tipográficos…) en texto pegado de PDFs, Slack o LLMs.
Es la **idea 4** de `../ideas-micro-apps.md`.

Un solo `index.html` vanilla — sin build, sin dependencias, sin backend. Todo corre en el navegador.

## Estado actual: ✅ publicado y funcionando
- **Live:** https://whatevaaar.github.io/pegarrapido/
- **Repo:** https://github.com/whatevaaar/pegarrapido (público)
- **Cuenta git/GitHub:** `whatevaaar` (user de git local configurado solo en esta carpeta)
- **Pages:** rama `master`, raíz `/` (build legacy). Cada push a `master` redeploya solo.
- **Buy Me a Coffee:** botón en el footer → https://buymeacoffee.com/emilianohil

## Archivos
- `index.html` — la app completa (HTML + CSS + JS inline).
- `README.md` — descripción corta + uso.
- `HANDOFF.md` — este archivo.

## Cómo funciona (arquitectura)
- **Editor con overlay:** un `<textarea>` con texto transparente encima de un backdrop
  (`#hl`) que renderiza el mismo texto resaltando los fantasmas. Scroll sincronizado por
  `transform: translate`. La alineación es exacta porque cada `<span>` contiene el carácter
  real; los invisibles (ancho 0) muestran su etiqueta vía `::after` en posición absoluta,
  sin afectar el layout.
- **Catálogo (`DEF` → `MAP`):** ~65 code points en 4 categorías, cada uno con nombre Unicode,
  reemplazo y abreviatura:
  - `inv` invisibles/control → se **borran** (ZWSP, BOM, soft hyphen, marcas bidi, etc.).
    Excepción: `U+2028`/`U+2029` → salto de línea.
  - `spc` espacios no estándar → **espacio normal**.
  - `quo` comillas/apóstrofos curvos → **rectos**.
  - `dsh` guiones y puntos tipográficos → **ASCII** (`-`, `...`).
  - `box` **bloques / box-drawing** usados como barra de cita o gutter (el `▎` de Claude
    Code, barras verticales `│┃`, sombras `░▒▓`, etc.) → se **borran**.
- **Reflow (pegado de chat/terminal):** el botón "Limpiar pegado de chat ⤵" quita la sangría
  y la barra de cita del inicio de cada línea (`reflow()` + regex `GUTTER`) y **reúne las
  líneas cortadas** por el ancho de la terminal en párrafos (línea vacía = salto de párrafo).
  Primero corre la limpieza de caracteres y luego el reflow. Limitación conocida: une todas
  las líneas no vacías consecutivas, así que listas o saltos intencionales se fusionan.
- **UI:** contador en vivo, leyenda con **casillas por categoría** (controlan qué se limpia),
  tooltips por carácter (`U+XXXX NOMBRE`), botones **Pegar ejemplo** / **Vaciar** /
  **Limpiar y copiar** (con fallback de `execCommand` si no hay `navigator.clipboard`).
- **Render:** `refresh()` recorre el texto por code point, agrupa texto normal en buffer y
  envuelve cada fantasma; está throttleado con `requestAnimationFrame` en el evento `input`.

## Decisiones de diseño tomadas
- **Guillemets `« »` NO se tocan** — son puntuación legítima en español/francés (evita falsos positivos).
- Guiones (em/en dash) y ellipsis **sí** se limpian por defecto, pero su categoría es
  desactivable con la casilla si quieres conservarlos.
- Nada de estado en la URL: el texto pegado puede ser largo o sensible, así que no se serializa.

## Cómo trabajar en esto
```bash
# editar: abrir index.html directo en el navegador (no hace falta server)
# publicar cambios:
git add -A && git commit -m "..."   # el autor será whatevaaar
git push                            # Pages redeploya en ~1-2 min
```
Nota: `user.name`/`user.email` están seteados **solo en este repo** (`whatevaaar`), no globalmente.

## Pasada de UX (2026-12-14)
Dos agentes (rol usuario + UI/UX) revisaron la app; ver `REVIEW.md` para el detalle. Se aplicó:
jerarquía del toolbar en grupos, botón de reflow renombrado "Reunir párrafos de chat ⤵",
leyenda como control claro (header "Limpiar:" + off tachado), **Deshacer** de un nivel,
**"Copiado ✓"** inline, estado vacío neutro, privacidad arriba, fix del bug reflow-vs-toggle, y
una pasada de accesibilidad (aria-labels, `aria-live`, `:focus-visible`, contraste AA,
`prefers-reduced-motion`, resumen accesible `#srsum`, alineación del overlay con el scrollbar).

## Posibles próximos pasos (no hechos)
- Resaltar también tabs mezclados con espacios / trailing whitespace (opcional, toggle aparte).
- Modo "diff" que muestre antes/después al limpiar.
- Contador de cuántos de cada carácter concreto (hoy agrupa por categoría).
- Dominio propio vía CNAME si se quiere.
- Favicon (hoy no tiene).
