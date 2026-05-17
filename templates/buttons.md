# Buttons — Template Library

4 botones listos para usar. Todos de 21st.dev, documentados con IDs, cuándo usar, dependencias y variables de adaptación.

---

## Tabla de selección rápida

| ID | Nombre | Técnica | Impacto | Performance | Ideal para |
|----|--------|---------|---------|-------------|------------|
| BTN-01 | Shimmer Button | CSS background-position animado | ★★☆☆☆ | ★★★★★ | CTAs secundarios, nav. Elegante, sutil. |
| BTN-02 | Shiny CTA Button | CSS @property + conic-gradient border | ★★★★★ | ★★★★☆ | CTA principal de landing. El más impactante. |
| BTN-03 | Neon Lime Button | Tailwind states + ripple + glow | ★★★★☆ | ★★★★★ | Dark themes. Gaming, energy, youth brands. |
| BTN-04 | Bluetooth Toggle Key | Checkbox + SVG animado + noise | ★★★★★ | ★★★☆☆ | Settings, device UI, demos tech premium. |

**Árbol de decisión rápido:**
```
¿CTA principal de landing?            → BTN-02 (Shiny)
¿CTA secundario / nav button?         → BTN-01 (Shimmer)
¿Dark theme / brand energético?       → BTN-03 (Neon Lime)
¿Toggle / settings / UI interactiva?  → BTN-04 (Bluetooth)
```

---

## BTN-01 — Shimmer Button

**Archivo:** `shimmer-button.tsx`
**Origen:** 21st.dev (Emerald UI)
**Técnica:** CSS `background-position` animado — un gradiente shimmer se desplaza horizontalmente sobre el botón. Light/dark mode nativo con `dark:` classes.

### Cuándo usarlo
- CTAs secundarios ("Ver más", "Explorar", "Continuar")
- Botones de navegación en navbar
- Cuando se necesita movimiento sutil sin gritar
- Proyectos con light theme o dark theme — funciona en ambos

### Cuándo NO usarlo
- Como CTA principal (demasiado sutil para convertir)
- Cuando hay muchos botones shimmer en pantalla (el movimiento cansa)
- Proyectos con identidad muy colorida (el shimmer es blanco/gris)

### Dependencias
```bash
npm install clsx tailwind-merge
```

### Keyframe requerido
Agregar a `tailwind.config.js` (Tailwind 3) o `globals.css` (Tailwind 4):

**Tailwind 3 — en `keyframes`:**
```js
keyframes: {
  shimmer2: {
    "0%":   { backgroundPosition: "0% 0%" },
    "100%": { backgroundPosition: "-200% 0%" },
  },
},
animation: {
  shimmer2: "shimmer2 2s infinite linear",
},
```

**Tailwind 4 — en `globals.css`:**
```css
@keyframes shimmer2 {
  0%   { background-position: 0% 0%; }
  100% { background-position: -200% 0%; }
}
```

### Props

| Prop | Tipo | Default | Descripción |
|------|------|---------|-------------|
| `children` | ReactNode | `'Shimmer'` | Texto del botón |
| `className` | string | — | Clases adicionales para override |
| `...props` | HTMLButtonAttributes | — | Todos los atributos nativos de button |

### Personalización de colores

**Dark SaaS (por defecto):**
```tsx
// El botón ya tiene dark: classes para negro/gris
<ShimmerButton>Get Started</ShimmerButton>
```

**Violeta (brand SaaS):**
```tsx
<ShimmerButton className="
  bg-[linear-gradient(110deg,#1e1b4b,45%,#312e81,55%,#1e1b4b)]
  dark:bg-[linear-gradient(110deg,#1e1b4b,45%,#4338ca,55%,#1e1b4b)]
  border-indigo-800 text-indigo-100
">
  Get Started
</ShimmerButton>
```

**Light premium:**
```tsx
<ShimmerButton className="
  bg-[linear-gradient(110deg,#f8f8f8,45%,#e2e2e2,55%,#f8f8f8)]
  border-zinc-200 text-zinc-700
">
  Learn More
</ShimmerButton>
```

### Velocidad del shimmer
El `animate-[shimmer2_2s_infinite_linear]` controla la velocidad. Cambiar `2s` por `1.5s` (más rápido) o `3s` (más sutil).

---

## BTN-02 — Shiny CTA Button

**Archivo:** `shiny-button.tsx`
**Origen:** 21st.dev
**Técnica:** CSS `@property` para animar propiedades custom (--gradient-angle) + `conic-gradient` en el borde + 3 pseudo-elementos (dots pattern, shimmer interior, glow breathe) + animación pausa-en-reposo / activa-en-hover

### Cuándo usarlo
- **CTA principal de landing page** — es el botón más impactante de la colección
- Hero section, sección de pricing, CTA final
- Proyectos dark que quieren el efecto "borde luminoso animado"
- Cuando hay UN solo CTA principal en la página

### Cuándo NO usarlo
- CTAs secundarios (demasiado llamativo, roba jerarquía)
- Proyectos light theme (el botón es negro con glow — no adapta bien a light)
- Más de 1-2 instancias por página
- Cuando el cliente quiere colores de marca específicos (la paleta es negra/azul)

### Dependencias
```bash
# Sin dependencias externas
# Usa style jsx — funciona nativo en Next.js
# En otros frameworks, mover los keyframes a globals.css
```

### Requisito: `style jsx`
El componente usa `<style jsx>` (styled-jsx, incluido en Next.js). **Si el proyecto no es Next.js**, extraer todos los `@keyframes` y `.shiny-cta` styles a `globals.css`:

```css
/* globals.css — extraer desde el componente: */
@property --gradient-angle { syntax: "<angle>"; initial-value: 0deg; inherits: false; }
@property --gradient-angle-offset { syntax: "<angle>"; initial-value: 0deg; inherits: false; }
@property --gradient-percent { syntax: "<percentage>"; initial-value: 5%; inherits: false; }
@property --gradient-shine { syntax: "<color>"; initial-value: white; inherits: false; }

.shiny-cta { /* ... todo el CSS del componente ... */ }

@keyframes gradient-angle { to { --gradient-angle: 360deg; } }
@keyframes shimmer { to { rotate: 360deg; } }
@keyframes breathe { from, to { scale: 1; } 50% { scale: 1.2; } }
```

### Props

| Prop | Tipo | Default | Descripción |
|------|------|---------|-------------|
| `children` | ReactNode | — | Texto del botón |
| `onClick` | function | — | Handler click |
| `className` | string | `""` | Clases adicionales |

### Personalizar el color del highlight
Las variables CSS controlan el color del glow:
```css
/* En .shiny-cta, cambiar: */
--shiny-cta-highlight: blue;           /* Color principal del borde */
--shiny-cta-highlight-subtle: #8484ff; /* Color en hover */
```

**Paletas por marca:**
```css
/* Violeta (SaaS premium) */
--shiny-cta-highlight: #7c3aed;
--shiny-cta-highlight-subtle: #a78bfa;

/* Cyan (tech/IA) */
--shiny-cta-highlight: #06b6d4;
--shiny-cta-highlight-subtle: #67e8f9;

/* Gold (lujo) */
--shiny-cta-highlight: #d97706;
--shiny-cta-highlight-subtle: #fbbf24;

/* Rosa (lifestyle/moda) */
--shiny-cta-highlight: #ec4899;
--shiny-cta-highlight-subtle: #f9a8d4;
```

Para cambiar colores en el componente, editar los valores en el `<style jsx>` directamente.

### Tamaño del botón
```css
/* En .shiny-cta, los defaults son: */
padding: 1.25rem 2.5rem;   /* py-5 px-10 aprox */
font-size: 1.125rem;        /* text-lg */

/* Para botón más compacto: */
padding: 0.875rem 2rem;
font-size: 1rem;

/* Para botón hero grande: */
padding: 1.5rem 3rem;
font-size: 1.25rem;
```

---

## BTN-03 — Neon Lime Button

**Archivo:** `neon-button-counter.tsx`
**Origen:** 21st.dev
**Técnica:** Tailwind utility classes para todos los estados (hover/active/focus/disabled) + ripple effect con `useState` + shimmer div + glow pulse div + `style jsx` para keyframes `pulse` y `bounceIn`

### Cuándo usarlo
- Dark backgrounds — el lime-400 brilla sobre oscuro
- Marcas energéticas: gaming, fitness, drinks, tech atrevido
- Cuando el CTA debe ser imposible de ignorar
- El `ButtonDemo` incluido es perfecto para demos interactivos con contador

### Cuándo NO usarlo
- Light themes (el lime-400 sobre blanco no funciona como en dark)
- Marcas conservadoras (financiero, legal, médico)
- Si la identidad visual usa una paleta de colores diferente (el lime es muy específico)

### Dependencias
```bash
# Sin dependencias externas
# Usa style jsx para keyframes
```

### Componentes exportados

| Componente | Descripción |
|-----------|-------------|
| `AnimatedButton` | El botón individual con todas las animaciones |
| `ButtonDemo` | Demo con dos botones (Increase/Decrease) y contador |

### Props de AnimatedButton

| Prop | Tipo | Default | Descripción |
|------|------|---------|-------------|
| `children` | ReactNode | `"BEGIN"` | Texto del botón |
| `disabled` | boolean | `false` | Estado deshabilitado (gris) |
| `onClick` | function | — | Handler click |
| `...props` | HTMLButtonAttributes | — | Atributos nativos |

### Cambiar el color del botón
El botón usa `lime-400/300` hardcoded en las clases Tailwind. Para cambiar a otro color, reemplazar todas las referencias:

```tsx
// Cambiar lime por otro color de Tailwind:
// lime → violet, cyan, emerald, rose, amber, etc.

// En el className del button:
"from-violet-400 to-violet-300"       // en reposo
"hover:from-violet-300 hover:to-violet-200"  // hover
"active:from-violet-600 active:to-violet-500" // active

// En el inline style, el boxShadow:
boxShadow: `
  0 8px 24px rgba(139, 92, 246, 0.4),  /* violet */
  0 4px 12px rgba(167, 139, 250, 0.3),
  inset 0 0 10px rgba(255, 255, 255, 0.2)
`
```

### Keyframes requeridos
Los keyframes `pulse` y `bounceIn` están en el `style jsx`. Si no se usa `style jsx`, agregar a globals.css:

```css
@keyframes pulse {
  0%   { transform: scale(1); opacity: 1; }
  50%  { transform: scale(1.3); opacity: 0.6; }
  100% { transform: scale(1.5); opacity: 0; }
}

@keyframes bounceIn {
  0%   { transform: perspective(200px) scale(0.7) rotateX(-20deg); opacity: 0; }
  50%  { transform: perspective(200px) scale(1.1) rotateX(5deg); opacity: 1; }
  100% { transform: perspective(200px) scale(1) rotateX(0); opacity: 1; }
}
```

### Uso del ButtonDemo como sección de stats
```tsx
// El ButtonDemo tiene la estructura para un contador visual
// Ideal para demos interactivos en presentaciones o páginas de producto
<ButtonDemo />
// Muestra: [Increase] [número] [Decrease]
```

---

## BTN-04 — Bluetooth Toggle Key

**Archivo:** `bluetooth-key.tsx`
**Origen:** 21st.dev
**Técnica:** HTML checkbox como toggle (label/input pattern) + SVG del símbolo Bluetooth animado con `stroke-dashoffset` + LED animado con keyframes + noise texture SVG filter + múltiples capas de efectos (`bg`, `bg-glow`, `led`, `corner`, `shine`)

### Cuándo usarlo
- Settings pages con toggles de alta calidad visual
- Product demos para hardware/IoT/tech devices
- Páginas de features que muestran conectividad o estados on/off
- Easter eggs / micro-interacciones premium en sitios de agencia
- Secciones "cómo funciona" con interactividad

### Cuándo NO usarlo
- Como toggle funcional en formularios de producción (es decorativo/visual)
- Cuando se necesita un toggle con label de texto variable
- Mobile-first crítico (el componente tiene tamaño fijo)
- Proyectos con poco CSS presupuestado (requiere CSS masivo custom)

### Dependencias
```bash
# Solo cn utility de shadcn
# @/lib/utils con función cn()
```

### CSS OBLIGATORIO
Este componente tiene estructura hardcoded con clases CSS custom (`.wrap`, `.button`, `.corner`, `.inner`, `.led`, `.bg`, `.bg-glow`, `.noise`, `.symbol`, `.symbol-path`, `.symbol-path-glow`). **Sin este CSS, el componente no renderiza.**

Agregar a `globals.css`:

```css
/* === BLUETOOTH KEY — CSS COMPLETO === */

.wrap {
  position: relative;
  display: flex;
  align-items: center;
  justify-content: center;
  width: 200px;
  height: 200px;
  cursor: pointer;
}

.wrap input {
  display: none;
}

.button {
  position: relative;
  display: flex;
  align-items: center;
  justify-content: center;
  width: 120px;
  height: 120px;
  border-radius: 28px;
  background: linear-gradient(145deg, #2a2a2a, #1a1a1a);
  box-shadow: 
    8px 8px 16px rgba(0,0,0,0.6),
    -4px -4px 12px rgba(255,255,255,0.05),
    inset 0 1px 0 rgba(255,255,255,0.1);
  z-index: 2;
  transition: transform 0.15s ease, box-shadow 0.15s ease;
}

.wrap input:checked ~ .button {
  transform: scale(0.96) translateY(2px);
  box-shadow: 
    4px 4px 8px rgba(0,0,0,0.6),
    -2px -2px 6px rgba(255,255,255,0.03),
    inset 0 1px 0 rgba(255,255,255,0.08);
}

.corner {
  position: absolute;
  inset: 0;
  border-radius: inherit;
  background: linear-gradient(135deg, rgba(255,255,255,0.08) 0%, transparent 50%);
  pointer-events: none;
}

.inner {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 70px;
  height: 70px;
}

.inner svg {
  width: 100%;
  height: 100%;
}

/* Symbol — estado default */
.symbol {
  fill: rgba(255,255,255,0.15);
  transition: fill 0.3s ease;
}

.wrap input:checked ~ .button .symbol {
  fill: rgba(100, 160, 255, 0.4);
}

/* Symbol path animado */
.symbol-path {
  fill: none;
  stroke: rgba(255,255,255,0.3);
  stroke-width: 8;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-dasharray: 650;
  stroke-dashoffset: 650;
  transition: stroke 0.3s ease;
}

.wrap input:checked ~ .button .symbol-path {
  stroke: rgba(100, 180, 255, 0.8);
  animation: symbolPath 3s ease-in-out infinite;
}

/* Glow path */
.symbol-path-glow {
  fill: none;
  stroke: transparent;
  stroke-width: 20;
  stroke-linecap: round;
  filter: blur(6px);
  stroke-dasharray: 650;
  stroke-dashoffset: 650;
}

.wrap input:checked ~ .button .symbol-path-glow {
  stroke: rgba(100, 180, 255, 0.3);
  animation: symbolPath 3s ease-in-out infinite;
}

/* LED */
.led {
  position: absolute;
  top: 22px;
  right: 22px;
  width: 10px;
  height: 10px;
  border-radius: 50%;
  background-color: black;
  box-shadow: 
    0 -10px 35px 17px transparent,
    inset 0 1px 2px 0px transparent,
    0 0 0px 3px rgb(0 0 0 / 10%),
    0 0 2px 4px transparent;
  transition: all 0.3s ease;
  z-index: 10;
}

.wrap input:checked ~ .led {
  background-color: #ffdf4e;
  box-shadow: 
    0 -10px 35px 17px rgba(255, 200, 0, 0.6),
    inset 0 1px 2px 0px white,
    0 0 0px 3px rgb(0 0 0 / 60%),
    0 0 2px 4px rgba(152, 119, 0, 0.3);
  animation: ledTurnOff 4s ease infinite 2s;
}

/* Background glow */
.bg {
  position: absolute;
  inset: 0;
  border-radius: 32px;
  background: #111;
  overflow: hidden;
  z-index: 1;
  box-shadow: 
    inset 0 -2px 0px -1px rgba(160, 160, 160, 0.3),
    inset 0 0 5px 1px black,
    inset 0 0 0 1px black;
  transition: box-shadow 0.3s ease;
}

.wrap input:checked ~ .bg {
  box-shadow: 
    inset 0 -2px 0px -1px rgba(255, 230, 120, 0.3),
    inset 0 0 5px 1px black,
    inset 0 0 0 1px black;
}

.shine-1, .shine-2 {
  position: absolute;
  border-radius: 50%;
  background: rgba(255,255,255,0.03);
}

.shine-1 {
  width: 60%;
  height: 40%;
  top: -10%;
  left: -10%;
  transform: rotate(-20deg);
}

.shine-2 {
  width: 40%;
  height: 60%;
  bottom: -15%;
  right: -10%;
  transform: rotate(20deg);
}

.bg-glow {
  position: absolute;
  inset: 0;
  border-radius: 32px;
  background: transparent;
  z-index: 0;
  opacity: 0;
  transition: opacity 0.3s ease;
}

.wrap input:checked ~ .bg-glow {
  background: radial-gradient(circle at 50% 100%, rgba(100, 160, 255, 0.15), transparent 60%);
  opacity: 1;
  animation: bgGlow 4s ease infinite 2s;
}

/* Noise overlay */
.noise {
  position: absolute;
  inset: 0;
  border-radius: 32px;
  overflow: hidden;
  opacity: 0.04;
  z-index: 20;
  pointer-events: none;
}
```

### Keyframes requeridos (en globals.css / index.css)
Los keyframes ya están en el CSS del template suministrado. Los principales:
- `bgGlow` — pulsación del fondo al activar
- `bgGlow2` — variante de pulsación
- `ledTurnOff` — secuencia LED apagado (parpadeo)
- `symbolPath` — animación del trazo SVG Bluetooth
- `symbolCircle` — fade de los círculos laterales

### Personalización

**Cambiar color del LED:**
```css
/* Reemplazar amarillo por azul Bluetooth real: */
.wrap input:checked ~ .led {
  background-color: #0073FF;
  box-shadow: 
    0 -10px 35px 17px rgba(0, 115, 255, 0.6),
    ...
}
```

**Cambiar color del glow del símbolo:**
```css
/* En .symbol-path y .symbol-path-glow, cambiar: */
stroke: rgba(100, 180, 255, 0.8);  /* azul actual */
stroke: rgba(134, 239, 172, 0.8);  /* verde */
stroke: rgba(192, 132, 252, 0.8);  /* violeta */
```

**Adaptar el tamaño:**
```css
.wrap   { width: 160px; height: 160px; }  /* más compacto */
.button { width: 95px; height: 95px; }
.inner  { width: 55px; height: 55px; }
```

### Nota: estado del toggle
El componente usa `<input type="checkbox">` como mecanismo de toggle. El estado on/off se controla por CSS (`:checked`), no por React state. Para leer el estado en React:
```tsx
// Agregar un onChange al input si se necesita el estado:
<input 
  id="button" 
  type="checkbox" 
  onChange={(e) => setIsOn(e.target.checked)}
/>
```
