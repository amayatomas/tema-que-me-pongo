# CLAUDE.md — Tema Shopify: Horizon v3.4.0

## Descripción del proyecto

Este repositorio contiene el **tema Horizon** (v3.4.0) de Shopify, desarrollado por Shopify Inc. Es un tema de tienda online construido con Liquid, JavaScript nativo (ES Modules) y CSS. No utiliza ningún bundler ni framework de frontend: todo el JS se carga directamente en el navegador mediante un `importmap`.

---

## Estructura del repositorio

```
.
├── assets/          # JS (ES Modules), CSS y SVGs
├── blocks/          # Bloques de sección (los prefijados con _ son internos/privados)
├── config/          # settings_schema.json y settings_data.json
├── layout/          # Layouts principales (theme.liquid, password.liquid)
├── locales/         # Archivos de traducción para 26+ idiomas
├── sections/        # Secciones de Shopify (Liquid)
├── snippets/        # Snippets reutilizables (Liquid)
└── templates/       # Templates de página (JSON y Liquid)
```

---

## Arquitectura de JavaScript

### Sin bundler / build step

El tema **no usa Webpack, Vite ni ningún bundler**. Los módulos JS se cargan directamente en el navegador con un `importmap` definido en `snippets/scripts.liquid`.

### Alias de módulos (`@theme/*`)

Todos los módulos JS usan el alias `@theme/*` que apunta a `assets/*`:

```js
import { Component } from '@theme/component';
import { ThemeEvents } from '@theme/events';
import { morph } from '@theme/morph';
```

Este alias se configura en `assets/jsconfig.json` (para el editor) y en el importmap de `snippets/scripts.liquid` (para el navegador).

### Configuración de tipos (`assets/jsconfig.json`)

- Target: **ES2020**
- `checkJs: true` — type-checking en archivos JS con JSDoc
- `noImplicitAny: true`
- `strictNullChecks: true`
- `noUncheckedIndexedAccess: true`

No se usa TypeScript compilado. Las anotaciones de tipo son JSDoc puro.

### Clase base `Component` (`assets/component.js`)

Todos los Web Components del tema extienden `Component`, que a su vez extiende `HTMLElement`:

```js
export class Component extends DeclarativeShadowElement { ... }
export class DeclarativeShadowElement extends HTMLElement { ... }
```

- Gestiona referencias a elementos hijo con atributo `ref` (accesibles via `this.refs`).
- Soporta Declarative Shadow DOM.
- Patrón de Web Components nativo, sin librerías externas.

### Sistema de eventos (`assets/events.js`)

Comunicación entre componentes mediante eventos del DOM:

| Evento | Clase | Descripción |
|---|---|---|
| `variant:selected` | `VariantSelectedEvent` | Variante seleccionada |
| `variant:update` | `VariantUpdateEvent` | Variante actualizada (con HTML nuevo) |
| `cart:update` | `CartUpdateEvent` | Carrito actualizado |
| `cart:error` | `CartErrorEvent` | Error al actualizar carrito |
| `filter:update` | `FilterUpdate` | Filtros de colección cambiados |
| `media:started-playing` | — | Media iniciada |

### DOM Morphing (`assets/morph.js`)

Se usa un algoritmo de morphing para actualizar el DOM de forma eficiente sin recargar la página. Los componentes usan `morph()` para parchar el HTML devuelto por la API de Shopify.

### Módulos principales

| Módulo | Descripción |
|---|---|
| `component.js` | Clase base para Web Components |
| `events.js` | Sistema de eventos del tema |
| `utilities.js` | Helpers: `requestIdleCallback`, `yieldToMainThread`, View Transitions |
| `morph.js` | DOM diffing/patching |
| `product-form.js` | Lógica de "Agregar al carrito" |
| `variant-picker.js` | Selector de variantes |
| `cart-drawer.js` | Drawer del carrito |
| `section-renderer.js` | Re-renderizado de secciones vía fetch |
| `section-hydration.js` | Hidratación de secciones |
| `media-gallery.js` | Galería de medios del producto |
| `predictive-search.js` | Búsqueda predictiva |
| `facets.js` | Filtros de colección (facets) |
| `recently-viewed-products.js` | Historial de productos vistos |
| `slideshow.js` / `layered-slideshow.js` | Slideshows |
| `view-transitions.js` | View Transitions API |
| `performance.js` | Métricas de rendimiento del carrito |

---

## Liquid: Secciones, Bloques y Snippets

### Convención de nombres en `blocks/`

- Archivos con prefijo `_` (ej. `_product-card.liquid`, `_product-media-gallery.liquid`) son **bloques internos/privados** utilizados por las secciones pero no directamente configurables por el merchant.
- Archivos sin prefijo (ej. `product-card.liquid`, `variant-picker.liquid`) son **bloques públicos** visibles en el editor de temas.

### Templates

Los templates en `templates/` son principalmente archivos **JSON** que referencian secciones. La excepción es `gift_card.liquid` (Liquid puro) y los archivos de password.

### Variable `closest.product`

En secciones de producto, el producto se pasa como `closest.product` a los bloques internos, no como `product` directamente.

### Objeto global `Theme` en JS

`snippets/scripts.liquid` inyecta un objeto global con traducciones y rutas:

```js
const Theme = {
  translations: { ... },  // Strings i18n
  routes: {               // URLs de la API del carrito, búsqueda, etc.
    cart_add_url,
    cart_change_url,
    cart_update_url,
    predictive_search_url,
    ...
  },
  template: { name },
};
```

---

## Configuración del tema

### `config/settings_schema.json`

Define todos los ajustes del tema accesibles desde el admin de Shopify. Categorías principales:

- Logo y favicon
- Colores y esquemas de color
- Tipografía
- Botones y tarjetas
- Carrito
- Medios (imágenes, videos)
- Transiciones de página

### `config/settings_data.json`

Valores actuales de la configuración. **Este archivo es gestionado por el admin de Shopify** y puede sobreescribirse. No editar manualmente salvo para pruebas locales.

---

## Localización (`locales/`)

- `en.default.json` — Traducciones del storefront (inglés, por defecto)
- `en.default.schema.json` — Traducciones de los labels del editor de temas
- `es.json` / `es.schema.json` — Español
- 26+ idiomas soportados en total

En Liquid se accede a las traducciones con el filtro `| t`:
```liquid
{{ 'actions.add_to_cart' | t }}
```

---

## Patrones importantes

### Añadir un nuevo componente JS

1. Crear el archivo en `assets/nuevo-componente.js`.
2. Extender `Component` de `@theme/component`.
3. Registrar el custom element: `customElements.define('nuevo-componente', NuevoComponente)`.
4. Añadir el `<script type="module">` en `snippets/scripts.liquid`.
5. Si otros módulos lo importan, añadirlo al importmap en `snippets/scripts.liquid`.

### Modificar ajustes del tema

1. Editar `config/settings_schema.json` para añadir nuevos ajustes.
2. Acceder en Liquid con `{{ settings.nombre_ajuste }}`.
3. Añadir traducciones en `locales/en.default.schema.json`.

### Añadir una nueva sección

1. Crear `sections/nueva-seccion.liquid`.
2. Definir el schema al final del archivo con `{% schema %}...{% endschema %}`.
3. Referenciarla en los templates JSON correspondientes.

---

## Notas de desarrollo

- **No hay servidor de desarrollo local** incluido en este repo. Se usa Shopify CLI (`shopify theme dev`) para desarrollo en tiempo real contra una tienda de Shopify.
- **No hay tests automatizados** en este repositorio.
- **No hay proceso de build**: los cambios en `assets/` se reflejan directamente.
- Los archivos en `assets/` deben ser JS válido ES2020 sin transpilación.
- Los SVGs en `assets/` son iconos del tema cargados inline via `{% render 'icon' %}` o directamente como asset.
