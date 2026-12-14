# Revisión UX — Pegarrápido

_Fecha: 2026-12-14. Dos agentes (rol usuario real + UI/UX senior) revisaron `index.html`._

## Resumen
Se lanzaron dos revisiones independientes. Los puntos donde **ambos coincidieron** son los
de mayor confianza y se atacaron primero. A continuación, lo aplicado y los reportes completos.

---

## ✅ Cambios aplicados en esta pasada

**Alineación / core**
- `scrollbar-gutter: stable` + `overflow-y: scroll` en el textarea y `paddingRight` dinámico
  del backdrop (`syncGutter()`) para que los resaltados no se desfasen del texto cuando aparece
  la barra de scroll. (Era el riesgo más serio: rompía el núcleo de la app.)

**Jerarquía / claridad**
- Toolbar reorganizado en grupos: "Ejemplo…" pasan a estilo *ghost*; "Vaciar"/"Deshacer" con
  hover destructivo; un *spacer* empuja a la derecha el botón de reflow (distinto, borde azul) y
  el primario "Limpiar y copiar".
- Botón de reflow renombrado "Limpiar pegado de chat" → **"Reunir párrafos de chat ⤵"** (acción
  distinta, no "otra limpieza").
- Leyenda ahora lleva header **"Limpiar:"**; al desmarcar una categoría, la pill se atenúa y el
  nombre se tacha (estado off inequívoco). Casillas más grandes (target táctil).
- Microcopy del hint: explica que las casillas **deciden qué se limpia** (no filtran la vista).
- Subtítulo reescrito para no técnicos ("¿Pegaste de Word, WhatsApp, PDF o ChatGPT…?").
- Mensaje de privacidad subido **arriba del editor** (antes solo en el footer tenue).
- Estado vacío neutro: "Esperando texto…" en vez de un "0" que parecía resultado.

**Feedback**
- Botón muestra **"Copiado ✓"** inline (1.5s) además del toast.

**Seguridad de datos del usuario**
- **Deshacer** (un nivel): tras limpiar/reflow/vaciar se puede restaurar el texto original.
  Escribir a mano invalida el deshacer.

**Bug corregido**
- El reflow quitaba la barra `▎` de inicio de línea **aunque desmarcaras "Bloque/gutter"**.
  Ahora el gutter respeta el toggle. (Irónicamente, al depurarlo se encontró un **nbsp fantasma**
  colado en la propia regex del código — el tipo de carácter que la app caza.)

**Accesibilidad**
- `aria-label` en textarea y en las casillas; `h1` con `aria-label="Pegarrápido"`.
- Resumen accesible (`#srsum`, `aria-live`) que anuncia qué se encontró sin depender del hover.
- `toast` con `role="status" aria-live="polite"`.
- `:focus-visible` en botones y `:focus-within` en el editor (antes `outline:none` sin reemplazo).
- Contraste AA: placeholder y footer subidos de `#4a5366`.
- `@media (prefers-reduced-motion)`.
- Etiquetas de invisibles: opacidad base + al `:hover` saltan al frente (legibles en clúster).

## Pendiente (mejoras mayores no hechas aún)
- Vista "antes/después" o diff al limpiar (hoy hay Deshacer de un nivel, suficiente por ahora).
- Inspección 100% por teclado de cada resaltado (hoy: resumen agregado accesible + hover/tap).
- Panel "Qué limpiar" aún más explícito / vincular visualmente filtro↔resaltados del editor.
- Rediseño del render para que desmarcar una categoría también apague sus resaltados en vivo.

---

## Reporte A — Rol usuario real

**Primera impresión:** el concepto se entiende, pero "carácter fantasma" es vago para no
técnicos y el editor arranca vacío/negro sin mostrar valor hasta pegar.

**ALTA:** (1) los dos botones de "Limpiar" se confunden; (2) la limpieza reemplaza el texto
in-situ sin deshacer → desconfianza; (3) toast de "copiado" débil y lejos de los botones.
**MEDIA:** "Ejemplo chat" y "barra ▎ de Claude" son jerga de nicho; las casillas son toggle con
efecto diferido y no es obvio; el hover de tooltips no funciona en móvil; inconsistencia reflow
vs. casilla "Bloque/gutter".
**BAJA:** privacidad en gris tenue al pie; em dash → guion por defecto (destructivo con
tipografía legítima); "Vaciar" vs "Limpiar" semánticamente cercanos.

**Lo que ya funciona bien:** editor transparente+backdrop fluido; catálogo muy completo; mensaje
de privacidad honesto; fallback de copiado; pluralización y estado "texto limpio ✓".

## Reporte B — UI/UX senior (heurístico + accesibilidad)

**Crítico:** (1) riesgo de desalineación del overlay por el scrollbar; (2) sin texto accesible
(textarea sin label, contador/toast sin `aria-live`) la app es una caja negra para lectores.
**Alto:** (3) jerarquía confusa entre los dos botones de limpieza; (4) toolbar denso con 5 botones
casi idénticos; (5) la leyenda no comunica que es un control.
**Medio:** feedback de copiado solo en toast efímero; estado "texto limpio ✓" compite con el
vacío; etiquetas de invisibles se encavalgan; contraste tenue de algunos resaltados.
**Bajo:** `transition` sin propiedad; emoji ⤵ sin semántica; `h1` leído "Pegar·rápido";
animaciones sin `prefers-reduced-motion`.
**Accesibilidad WCAG:** spans no focusables (inspección solo por hover); `#in` con `outline:none`
sin reemplazo; footer `#4a5366` y placeholder fallan AA; targets táctiles de pills < mínimo.
