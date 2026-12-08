# Altura Cowork · Landing page (Simulacro Frontend)

Landing page de **Altura Cowork**, una red de coworking en Medellín. Es un simulacro de prueba técnica: una sola página (`index.html`) con HTML5 semántico y CSS propio, **sin JavaScript propio**.

> Estado: en progreso. El HTML de todas las secciones está hecho; el CSS va por la sección "Nosotros".

---

## Estructura del proyecto

```
altura-landing-<nombre>-<apellido>/
├── index.html
├── css/
│   └── styles.css
└── assets/
    ├── img/
    │   └── Oficinaoficial.png
    └── icons/
```

## Decisiones técnicas

| Decisión | Motivo |
|---|---|
| **CSS puro** (no Tailwind ni Bootstrap) | La rúbrica pide tokens en `:root`, `@media (min-width)`, `scroll-snap`, `:invalid:not(:placeholder-shown)` y gradientes; en CSS puro se escriben directo y es más fácil explicar cada línea. Se probó Tailwind y se descartó. |
| **Mobile-first** | Estilos base para móvil y `@media (min-width: 768px)` para crecer. |
| **Menú móvil sin JS** | Patrón `checkbox` + `label` + selector `:checked ~ .main-nav`. |
| **Carrusel de opiniones sin JS** | `overflow-x: auto` + `scroll-snap` en móvil; los 3 indicadores son enlaces a `#testimonial-1..3`. |
| **Header no fijo** | Se quitó `position: sticky`; por eso no se necesita `scroll-margin-top`. |
| **Hero sin líneas diagonales** | Decisión propia: solo `radial-gradient`. El enunciado también menciona `repeating-linear-gradient`, así que puede restar un poco de fidelidad. |

## Tokens del sistema de diseño (`:root`)

| Token | Valor | Uso |
|---|---|---|
| `--color-bg` | `#0F1720` | Fondo general |
| `--color-surface` | `#1A2535` | Tarjetas |
| `--color-footer` | `#131D2A` | Pie de página |
| `--color-accent` | `#FFB347` | Botones, íconos, etiquetas, título destacado |
| `--color-text` | `#FFFFFF` | Títulos y texto principal |
| `--color-muted` | `#94A3B8` | Párrafos secundarios |
| `--color-on-accent` | `#0F1720` | Texto sobre ámbar |
| `--color-error` | `#FF6B6B` | Campo de correo inválido |
| `--radius-pill` | `999px` | Botones, inputs, etiquetas |
| `--radius-card` | `20px` | Tarjetas e imagen de "Nosotros" |

Tipografía: **Poppins** (400, 500, 600, 700) cargada desde Google Fonts.

---

## Lo que ya está hecho

### HTML (`index.html`)

- `<!DOCTYPE html>`, `lang="es"`, `charset`, `viewport`, `<title>` y `<meta name="description">`.
- Landmarks: `<header>`, `<nav>` con `aria-label`, `<main>`, `<section>` con `id` y título, `<footer>`.
- Ids de sección según el enunciado: `#home`, `#about`, `#spaces`, `#faq`, `#testimonials`.
- Un solo `<h1>` con la parte destacada en un `<span>` ("Espacios que impulsan").
- Formularios con `<label>` asociado (clase `visually-hidden`), `type="email"`, `required`, `autocomplete="email"`, `action="#faq"` y `<button type="submit">`. Ids únicos: `hero-email` y `faq-email`.
- Imagen de "Nosotros" con `alt` descriptivo, `width`, `height` y `loading="lazy"`.
- Espacios como lista `<ul>`/`<li>` con `<h3>`, `<p>` e íconos SVG inline (Lucide: monitor, key, users) con `aria-hidden="true"`.
- Preguntas frecuentes con `<details>` y `<summary>`.
- Opiniones: un `<article>` por tarjeta, con `<figure>`, `<blockquote>` y `<figcaption>`; avatares con iniciales (LM, AC, SR) y un único `<nav class="carousel-dots">` después de las tres tarjetas.

### CSS (`css/styles.css`)

1. **Header y navegación**: flex, logo con `Cowork` en color acento, botón "Menú" (label del checkbox), enlaces ocultos en móvil hasta marcar el checkbox, fila horizontal desde 768 px. Estados `:hover`, `:focus-visible` y `:active` con `transition`; áreas táctiles de 44 px.
2. **Clase `.visually-hidden`**: oculta checkbox y labels sin quitarlos del teclado ni de los lectores de pantalla.
3. **Hero**: contenido centrado con flex en columna, título con `clamp()`, `span` en bloque con color acento, párrafo en `--color-muted` con `max-width`, fondo con `radial-gradient` ámbar.
4. **Formularios y botones** (`.signup-form`, `.btn-primary`): input y botón apilados a ancho completo en móvil y en fila desde 768 px; error del correo solo con CSS usando `:invalid:not(:placeholder-shown)` y un mensaje `.form-error` que aparece con el selector `~`.
5. **Nosotros** (`.about`): Grid de una columna en móvil y dos (`1fr 1fr`) desde 768 px, con `.about-content` agrupando el texto e imagen responsive (`width: 100%; height: auto`).

---

## Pendiente

**CSS**
- [ ] Estilo de `.section-tag` (etiqueta en píldora), título, párrafo y enlace "Ver espacios →" de Nosotros.
- [ ] Espacios: `.space-list`, `.space-card` (Grid con el ícono ocupando dos filas) e ícono en círculo ámbar.
- [ ] Preguntas frecuentes (`.faq-list`, `details`/`summary`) y bloque del boletín en dos columnas.
- [ ] Carrusel de opiniones: `.testimonial-track` con `scroll-snap`, tarjetas, avatares y `.carousel-dots` (ocultos en escritorio).
- [ ] Footer (`.site-footer`).
- [ ] Revisar a 320 px (sin scroll horizontal), 768 px y 1024 px.

**HTML (correcciones detectadas)**
- [ ] Añadir `aria-describedby` y el `<p class="form-error">` a los dos formularios (ids distintos: `hero-email-error` y `faq-email-error`).
- [ ] Reemplazar el header por la versión con `site-header`, `menu-toggle`, `menu-button` y `main-nav`.
- [ ] Corregir "Navegacion" → "Navegación" en el `aria-label`.
- [ ] FAQ: las respuestas van en `<p>` (no en `<ul><li>`) y sin `<span>` dentro de `<summary>`.
- [ ] Clases para los `<div>` sin clase (`faq-list` ya está; falta `testimonial-track`, el contenedor del boletín, etc.) y clase `section-tag` en los `<span>` de etiqueta.
- [ ] Envolver los enlaces del footer en un `<nav aria-label="...">`.
- [ ] Mensaje de la sección "Opiniones": falta la etiqueta `Opiniones` sobre el título.
- [ ] Corregir el espacio en el `<h1>` entre `</span>` y "tu forma de trabajar" (si el `span` no es `display: block`).

**Plus (opcional)**
- [ ] Sección `#pricing` con 3 planes (Flexible, Equipo destacado, Empresa), botón "Quiero este plan" a `#faq` y enlace "Precios" en el nav.

**Revisión final**
- [ ] Validar en validator.w3.org con 0 errores.
- [ ] Probar con teclado (foco visible en todo).
- [ ] Verificar que no haya `!important`, estilos en línea ni selectores por `id`.

---

## Notas

- Ninguno de los fragmentos de CSS se probó todavía en un navegador: revisar siempre a 320 px y a 768 px.
- Los íconos Lucide se escribieron de memoria; conviene compararlos con [lucide.dev](https://lucide.dev) (`monitor`, `key`, `users`).
- Limitación conocida del menú sin JS: en móvil no se cierra solo al tocar un enlace.
- El color de hover del botón (`#ffc271`) no está en los tokens; alternativa: `filter: brightness(1.1)`.