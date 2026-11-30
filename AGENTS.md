# 🤖 AGENTS.md — Directrices para Agentes de IA y Desarrolladores

> **Importante:** Este documento define las directrices, arquitectura y reglas estrictas de desarrollo para cualquier agente de IA o colaborador que trabaje en el proyecto **Ros & May Atelier Dulce**.

---

## 📌 1. Visión General del Proyecto

- **Nombre del Proyecto:** Ros & May Atelier Dulce — Pastelería & Repostería Artesanal.
- **Tipo de Aplicación:** Sitio web portafolio estático, responsivo, de una sola página (SPA/Landing Page).
- **Objetivo:** Exhibir el catálogo de tortas y pasteles artesanales, presentar al equipo fundador y facilitar la captación de pedidos personalizados mediante WhatsApp.

---

## 🚫 2. Reglas Estrictas y Restricciones Tecnológicas

1. **NO cambiar el stack tecnológico:**
   - La web debe mantenerse 100% como un proyecto estático nativo: **HTML5, CSS3 puro y JavaScript Vanilla**.
   - **PROHIBIDO** introducir frameworks o librerías pesadas (como React, Vue, Angular, Svelte, Tailwind CSS, Bootstrap JS/CSS bundle, jQuery, etc.).
   - **PROHIBIDO** añadir bundlers o herramientas de empaquetado (como Vite, Webpack, Parcel, Rollup).
   - **PROHIBIDO** requerir `npm install`, Node.js o dependencias de compilación para ejecutar la web.
   - La web debe poder abrirse y funcionar **inmediatamente** haciendo doble clic sobre `index.html` en cualquier navegador web moderno.

2. **NO modificar archivos del sitio sin consentimiento:**
   - Si se requiere realizar algún cambio estructural o visual en la página, **se debe informar y consultar al usuario previamente**.

3. **Preservar la integridad de la documentación:**
   - Mantener comentarios explicativos en el código fuente.

---

## 🎨 3. Identidad Visual y Guía de Estilos

Cualquier adición visual debe respetar estrictamente la identidad de marca definida:

- **Estética:** Femenina, elegante, limpia, cálida y artesanal.
- **Paleta de Colores (definida en variables CSS en `css/styles.css`):**
  - **Tonos Rosa Pastel:**
    - `--pink-50: #FFF5F7`
    - `--pink-100: #FCE4EC`
    - `--pink-200: #FCD5DE`
    - `--pink-300: #F8B4C4`
    - `--pink-400: #EE8CA3`
    - `--pink-500: #DF6C8A`
    - `--pink-600: #C24D6D`
  - **Blanco Crema y Fondos:**
    - `--cream-white: #FFFDF9`
    - `--cream-surface: #FAF6F0`
    - `--cream-card: #FFFFFF`
    - `--cream-warm: #F7EFE7`
  - **Acentos en Dorado Suave y Beige:**
    - `--gold-primary: #C5A059`
    - `--gold-light: #E6CA65`
    - `--gold-soft: #DFBA73`
    - `--beige-100: #FAF3EC`
    - `--beige-200: #EED9C4`
- **Tipografía:**
  - Encabezados principales: `'Playfair Display', serif`
  - Acentos cursivos/caligráficos: `'Alex Brush', cursive`
  - Textos de lectura y controles: `'Plus Jakarta Sans', sans-serif`

---

## 👥 4. Roles del Negocio (Inmutables)

El negocio está dirigido por 2 personas con roles perfectamente diferenciados en la sección "Quiénes Somos":

1. **Roscelis:**
   - **Rol:** Chef Pastelera y encargada de la creación, horneado y decoración de las tortas.
   - **Especialidades:** Masas húmedas y esponjosas, rellenos artesanales gourmet, buttercream suizo, flores de azúcar y drip cakes.

2. **Maykelis:**
   - **Rol:** Encargada del área administrativa, estrategia de ventas, publicidad y atención al cliente.
   - **Especialidades:** Atención personalizada de pedidos, asesoría en porciones, coordinación de entregas y marketing.

---

## 📁 5. Estructura de Archivos

```
c:\Users\mayke\Downloads\My-Portfolio-main\
│
├── index.html            # Estructura semántica completa del sitio
├── README.md             # Documentación general y guía de visualización
├── AGENTS.md             # Directrices técnicas para agentes y desarrolladores
│
├── css/
│   └── styles.css        # Hoja de estilos principal (variables, grid, animaciones, responsive)
│
├── js/
│   └── script.js         # Lógica interactiva (filtros, lightbox, WhatsApp, año dinámico)
│
└── assets/
    └── images/           # Recursos vectoriales y gráficos locales (SVG)
        ├── logo.svg
        ├── roscelis.svg
        ├── maykelis.svg
        ├── cake-wedding-luxury.svg
        ├── cake-vintage-pink.svg
        ├── cake-drip-chocolate.svg
        ├── cake-berries-cream.svg
        ├── cake-bento-sweet.svg
        ├── cake-macaron-tower.svg
        ├── cake-velvet-gold.svg
        └── cake-citrus-meringue.svg
```

---

## ⚙️ 6. Convenciones de Desarrollo y Mantenimiento

### 6.1 Cómo agregar un nuevo pastel a la Galería
Si en el futuro se necesita añadir un nuevo producto:
1. En [`index.html`](index.html), dentro del contenedor `.gallery-grid`, agregar un nuevo bloque `.gallery-item` con los atributos `data-category` y `data-cake-key`.
2. Incluir una imagen con fallback: `onerror="this.onerror=null; this.src='assets/images/tu-svg.svg';"`.
3. En [`js/script.js`](js/script.js), registrar la clave correspondiente en el objeto `cakesData` con su título, categoría, descripción, porciones, maridaje e imagen para que funcione en el **Modal Lightbox**.

### 6.2 Pie de Página (Footer)
- Debe mantenerse siempre la leyenda de derechos reservados:
  ```html
  <p class="footer-copyright">
    © <span id="current-year">2026</span> Ros & May Atelier Dulce. Todos los derechos reservados.
  </p>
  ```
- El script `js/script.js` actualiza automáticamente el elemento con ID `current-year` con `new Date().getFullYear()`.

### 6.3 Enlaces a WhatsApp
- Los enlaces de pedidos están dirigidos al número comercial configurado en formato internacional (`https://wa.me/<numero>?text=<mensaje_urlencodeado>`).
- Al ajustar números de teléfono, actualizar tanto el botón flotante, los botones de los pasteles como el formulario de cotización en `js/script.js`.

---

## 🧪 7. Pruebas y Verificación

- No requiere servidores externos ni builds.
- Para verificar cualquier cambio: abrir directamente `index.html` en un navegador o mediante una extensión ligera de servidor local (ej. *Live Server* de VS Code).
- Comprobar que:
  - El diseño sea responsivo en móvil (<768px), tablet (<1024px) y desktop.
  - Los filtros de la galería funcionen sin recargar la página.
  - El modal lightbox se abra y cierre correctamente (vía botón `X`, clic de fondo o tecla `Escape`).
  - La navegación fluida (scroll suave) funcione hacia todas las secciones.

