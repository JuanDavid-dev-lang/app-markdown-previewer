# Markdown Live Previewer

Mini editor de Markdown con vista previa en vivo, tipo mini-Typora, construido
100% con HTML/CSS/JS vanilla — **sin ninguna librería externa de parseo de
markdown** (nada de `marked.js`, `showdown`, ni CDNs). El parser de markdown
está escrito desde cero en `script.js`.

## Cómo usarlo

Abre `index.html` en el navegador. No requiere build, backend ni
instalación de dependencias.

- Escribe markdown en el panel izquierdo (o usa la vista "Editar" en mobile).
- La vista previa (panel derecho, o vista "Preview" en mobile) se actualiza
  en vivo con un debounce de ~130ms.
- El contenido se guarda automáticamente en `localStorage` mientras escribes.
- Usa la toolbar para insertar sintaxis rápido (negrita, itálica,
  encabezado, listas, enlace, código).
- Botón **Descargar .md** exporta el contenido actual como archivo
  `documento.md` (generado en el navegador con `Blob` + `URL.createObjectURL`,
  sin servidor).
- Botón de tema (🌙/☀️) alterna entre modo oscuro y claro.

## Sintaxis soportada por el parser propio

El parser vive en `script.js`, organizado en:

1. **Escape de HTML** (`escapeHtml`) — se ejecuta primero, sobre el texto
   crudo del usuario, antes de aplicar cualquier regla de markdown.
2. **Parser inline** (`parseInline`) — negrita, itálica, código inline,
   enlaces.
3. **Parser de bloques** (`parseMarkdown`) — recorre el documento línea por
   línea con un pequeño estado (bloque de código abierto, lista abierta,
   cita abierta, párrafo en construcción).

Sintaxis reconocida:

| Elemento              | Sintaxis                          |
|------------------------|-----------------------------------|
| Encabezados (h1–h6)   | `# texto`, `## texto`, ... `###### texto` |
| Negrita               | `**texto**` o `__texto__`         |
| Itálica               | `*texto*` o `_texto_`             |
| Código inline         | `` `code` ``                      |
| Bloque de código      | ```` ```código``` ````            |
| Cita                  | `> texto` (líneas consecutivas se agrupan en una sola cita) |
| Lista con viñetas     | `- item`, `* item` o `+ item`     |
| Lista numerada        | `1. item`, `2. item`, ...         |
| Enlaces               | `[texto](https://url.com)`        |
| Línea horizontal      | `---`, `***` o `___` (3+ caracteres, solos en la línea) |
| Párrafos              | Líneas separadas por una línea en blanco |

Los bloques de código no aplican formato inline a su contenido (se muestran
tal cual, ya escapados).

## Por qué se escapa el HTML antes de parsear (seguridad)

El resultado del parser se inyecta en el DOM con `innerHTML`. Si el texto
del usuario se interpretara "tal cual" sin escapar, algo como
`<script>alert(1)</script>` escrito en el textarea se ejecutaría en la
vista previa (XSS).

Por eso el flujo es:

1. **Escapar primero**: todo el texto crudo pasa por `escapeHtml()`, que
   convierte `<`, `>`, `&`, `"` y `'` en sus entidades HTML. En este punto
   `<script>` se convierte en el texto literal `&lt;script&gt;`, inofensivo.
2. **Parsear después**: las reglas de markdown corren sobre ese texto ya
   escapado. El propio parser es el único que reintroduce etiquetas HTML
   reales (`<strong>`, `<em>`, `<code>`, `<a>`, `<h1>`, etc.), de forma
   controlada y predecible — nunca etiquetas que vinieran directamente del
   input del usuario.

Esto garantiza que cualquier HTML que el usuario escriba en el editor
aparezca como texto plano en la vista previa, nunca se ejecute.

## Estructura de archivos

```
index.html    Estructura de la página (toolbar, panes, tabs móviles)
styles.css    Estilos (tema claro/oscuro, layout split-screen y responsive)
script.js     Parser de markdown propio + lógica de la UI
README.md     Este archivo
```
