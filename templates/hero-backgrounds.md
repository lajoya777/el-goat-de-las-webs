# Hero Backgrounds — Template Library

5 heroes listos para usar. Todos de 21st.dev, adaptados al sistema visual del proyecto.

---

## Tabla de selección rápida

| ID | Nombre | Técnica | Impacto | Performance | Ideal para |
|----|--------|---------|---------|-------------|------------|
| HERO-01 | Full-Screen Photo Hero | Imagen + CSS animations | ★★★★☆ | ★★★★★ | Viajes, lujo, marcas con foto de impacto |
| HERO-02 | Interactive Gradient Blobs | CSS custom props + SVG filter + mouse tracking | ★★★★☆ | ★★★★☆ | SaaS tech, agencias, dark theme |
| HERO-03 | Aurora Background | Pure CSS gradients animados | ★★★☆☆ | ★★★★★ | Crypto, IA, tech etéreo, light/dark |
| HERO-04 | WebGL Shader Gradient | @paper-design/shaders-react (WebGL) | ★★★★☆ | ★★★☆☆ | Lifestyle, creatividad, color vibrante |
| HERO-05 | 3D Scroll Storytelling | Three.js + GSAP + ScrollTrigger + Bloom | ★★★★★ | ★★☆☆☆ | Portafolios, agencias premium, experiencias |

**Regla de selección:**
- Tienes foto de alta calidad → HERO-01
- Quieres dark SaaS moderno → HERO-02
- Quieres algo etéreo sin carga JS → HERO-03
- Quieres color vivo y orgánico → HERO-04
- El cliente paga por una experiencia → HERO-05

---

## HERO-01 — Full-Screen Photo Hero

**Archivo:** `responsive-hero-banner.tsx`
**Origen:** 21st.dev
**Técnica:** Imagen de fondo full-screen + navbar glassmorphism + CSS keyframe animations

### Cuándo usarlo
- La imagen ES el argumento visual — no el código
- Marcas aspiracionales: viajes, espacial, lujo, aventura
- Cuando se necesita nav + badge + hero + partners en un solo componente
- Proyectos con presupuesto de animación bajo pero necesitan impacto inmediato

### Cuándo NO usarlo
- Marca sin fotografía de calidad (mínimo 3840px wide, bien compuesta)
- SaaS con UI screenshot como hero visual
- Proyectos light-theme donde el glassmorphism no funciona

### Dependencias
```bash
npm install tw-animate-css
```
```html
<!-- Google Fonts -->
<link href="https://fonts.googleapis.com/css2?family=Instrument+Serif&family=Inter:wght@400;500;600&display=swap" rel="stylesheet">
```

### CSS requerido (globals.css / index.css)
```css
@import "tw-animate-css";

@keyframes fadeSlideIn {
  from { opacity: 0; transform: translateY(20px); }
  to   { opacity: 1; transform: translateY(0); }
}

/* Clases de animación escalonada */
.animate-fade-slide-in-1 { animation: fadeSlideIn 0.6s ease forwards; animation-delay: 0.1s; opacity: 0; }
.animate-fade-slide-in-2 { animation: fadeSlideIn 0.6s ease forwards; animation-delay: 0.3s; opacity: 0; }
.animate-fade-slide-in-3 { animation: fadeSlideIn 0.6s ease forwards; animation-delay: 0.5s; opacity: 0; }
.animate-fade-slide-in-4 { animation: fadeSlideIn 0.6s ease forwards; animation-delay: 0.7s; opacity: 0; }
```

### Props / Variables de adaptación

| Prop | Tipo | Descripción |
|------|------|-------------|
| `backgroundImageUrl` | string | URL imagen de fondo (mínimo 3840px wide) |
| `logoUrl` | string | Logo en navbar (100×40px ideal) |
| `navLinks` | NavLink[] | Array de `{ label, href, isActive? }` |
| `ctaButtonText` | string | Botón pill blanco en navbar |
| `badgeLabel` | string | Pill pequeño dentro del badge (ej: "New") |
| `badgeText` | string | Texto del anuncio (ej: "Lanzamiento Q1 2025") |
| `title` | string | Primera línea del headline (Instrument Serif) |
| `titleLine2` | string | Segunda línea del headline |
| `description` | string | Párrafo descriptivo (max 2 líneas recomendado) |
| `primaryButtonText` | string | CTA principal (glass pill) |
| `secondaryButtonText` | string | CTA secundario (ghost + ícono play) |
| `partnersTitle` | string | Texto encima de logos (social proof) |
| `partners` | Partner[] | Array de `{ logoUrl, href }` |

### Adaptaciones frecuentes

**Cambiar el estilo del headline:**
```tsx
// Original: font-instrument-serif (serif elegante)
// Para SaaS: cambiar a font-bold font-sans tracking-tight
<h1 className="text-7xl font-black font-sans tracking-tight text-white">
```

**Quitar la sección de partners:**
```tsx
// Simplemente no pasar el prop `partners` o pasarlo como array vacío
<ResponsiveHeroBanner partners={[]} partnersTitle="" />
```

**Ajustar el overlay oscuro:**
```tsx
// En el componente, la línea ring-1 ring-black/30 controla el tinte
// Para imagen más oscura: cambiar a bg-black/40 sobre la imagen
<div className="absolute inset-0 bg-black/40" />
```

---

## HERO-02 — Interactive Gradient Blobs

**Archivo:** `background-gradient-animation.tsx`
**Origen:** 21st.dev (Aceternity UI)
**Técnica:** 5 blobs radiales animados con CSS keyframes + SVG goo filter + mouse tracking interactivo

### Cuándo usarlo
- Dark SaaS, tech, agencias creativas, crypto
- Cuando se quiere un fondo dinámico sin el peso de Three.js
- Proyectos donde el fondo debe reaccionar al mouse
- Cuando el hero content va encima como `children`

### Cuándo NO usarlo
- Proyectos light-theme (los blobs funcionan con blend-mode hard-light sobre fondo oscuro)
- Cuando el contenido del hero es muy denso (los colores pueden competir con texto)
- Mobile-first donde el mouse interaction no aplica

### Dependencias
```bash
# Sin dependencias externas — solo cn utility de shadcn
# Requiere @/lib/utils con la función cn()
```

### tailwind.config.js (Tailwind 3) — Agregar a `theme.extend`
```js
animation: {
  first:  "moveVertical 30s ease infinite",
  second: "moveInCircle 20s reverse infinite",
  third:  "moveInCircle 40s linear infinite",
  fourth: "moveHorizontal 40s ease infinite",
  fifth:  "moveInCircle 20s ease infinite",
},
keyframes: {
  moveHorizontal: {
    "0%":   { transform: "translateX(-50%) translateY(-10%)" },
    "50%":  { transform: "translateX(50%) translateY(10%)" },
    "100%": { transform: "translateX(-50%) translateY(-10%)" },
  },
  moveInCircle: {
    "0%":   { transform: "rotate(0deg)" },
    "50%":  { transform: "rotate(180deg)" },
    "100%": { transform: "rotate(360deg)" },
  },
  moveVertical: {
    "0%":   { transform: "translateY(-50%)" },
    "50%":  { transform: "translateY(50%)" },
    "100%": { transform: "translateY(-50%)" },
  },
},
```

### Props / Variables de adaptación

| Prop | Tipo | Default | Descripción |
|------|------|---------|-------------|
| `gradientBackgroundStart` | string | `"rgb(108, 0, 162)"` | Color inicio del fondo base |
| `gradientBackgroundEnd` | string | `"rgb(0, 17, 82)"` | Color fin del fondo base |
| `firstColor` — `fifthColor` | string | varios | Colores RGB de cada blob (formato `"R, G, B"`) |
| `pointerColor` | string | `"140, 100, 255"` | Color del blob que sigue el cursor |
| `size` | string | `"80%"` | Tamaño de cada blob relativo al contenedor |
| `blendingValue` | string | `"hard-light"` | CSS mix-blend-mode — `"screen"` para efecto más suave |
| `interactive` | boolean | `true` | Activa/desactiva el blob que sigue el cursor |
| `children` | ReactNode | — | Contenido del hero encima de los blobs |
| `className` | string | — | Classes para el wrapper del contenido |
| `containerClassName` | string | — | Classes para el contenedor principal |

### Paletas de color por tipo de marca

**SaaS Tech (violeta-azul):**
```tsx
gradientBackgroundStart="rgb(15, 10, 40)"
gradientBackgroundEnd="rgb(5, 5, 20)"
firstColor="99, 102, 241"   // indigo-500
secondColor="139, 92, 246"  // violet-500
thirdColor="59, 130, 246"   // blue-500
```

**Agencia Bold (naranja-magenta):**
```tsx
gradientBackgroundStart="rgb(20, 10, 10)"
gradientBackgroundEnd="rgb(10, 5, 20)"
firstColor="251, 146, 60"   // orange-400
secondColor="236, 72, 153"  // pink-500
thirdColor="168, 85, 247"   // purple-500
```

**Crypto/Web3 (verde-azul):**
```tsx
gradientBackgroundStart="rgb(5, 20, 15)"
gradientBackgroundEnd="rgb(5, 10, 30)"
firstColor="34, 197, 94"    // green-500
secondColor="6, 182, 212"   // cyan-500
thirdColor="99, 102, 241"   // indigo-500
```

---

## HERO-03 — Aurora Background

**Archivo:** `aurora-background.tsx`
**Origen:** 21st.dev (Aceternity UI)
**Técnica:** CSS repeating-linear-gradient con animación aurora (60s loop) + mask radial gradient

### Cuándo usarlo
- Tech, IA, crypto, SaaS que quiere algo etéreo y elegante
- Proyectos que necesitan soporte nativo light/dark mode
- Cuando performance es crítica (pure CSS, cero JavaScript para el fondo)
- Como wrapper de secciones, no solo hero (pricing, features)

### Cuándo NO usarlo
- Marcas muy coloridas o de lifestyle (la aurora es azul-violeta por naturaleza)
- Cuando se necesita un fondo personalizable por el cliente en CMS
- Safari tiene soporte parcial — verificar si el target audience usa Safari mayoritariamente

### Dependencias
```bash
npm install framer-motion
```

**tailwind.config.js — Plugin requerido:**
```js
const { default: flattenColorPalette } = require("tailwindcss/lib/util/flattenColorPalette");

module.exports = {
  plugins: [addVariablesForColors],
};

function addVariablesForColors({ addBase, theme }) {
  let allColors = flattenColorPalette(theme("colors"));
  let newVars = Object.fromEntries(
    Object.entries(allColors).map(([key, val]) => [`--${key}`, val])
  );
  addBase({ ":root": newVars });
}
```

**Keyframe en tailwind.config.js:**
```js
animation: { aurora: "aurora 60s linear infinite" },
keyframes: {
  aurora: {
    from: { backgroundPosition: "50% 50%, 50% 50%" },
    to:   { backgroundPosition: "350% 50%, 350% 50%" },
  },
},
```

### Props / Variables de adaptación

| Prop | Tipo | Default | Descripción |
|------|------|---------|-------------|
| `showRadialGradient` | boolean | `true` | Máscara radial en esquina superior derecha — dar false para aurora full-screen |
| `className` | string | — | Clases del contenedor principal |
| `children` | ReactNode | — | Contenido sobre la aurora |

### Personalizar los colores de la aurora
Los colores están hardcoded en el className del componente. Para cambiarlos, editar directamente las variables CSS:
```css
/* En el className, estos valores controlan la aurora: */
--aurora: repeating-linear-gradient(
  100deg,
  var(--blue-500)_10%,    /* cambiar por cualquier color Tailwind */
  var(--indigo-300)_15%,
  var(--blue-300)_20%,
  var(--violet-200)_25%,
  var(--blue-400)_30%
)
```

**Aurora verde (IA/biotech):**
```
var(--emerald-500), var(--teal-300), var(--cyan-300), var(--green-200), var(--teal-400)
```

**Aurora cálida (lifestyle premium):**
```
var(--amber-500), var(--rose-300), var(--orange-300), var(--pink-200), var(--amber-400)
```

---

## HERO-04 — WebGL Shader Gradient (Grain)

**Archivo:** `paper-design-shader-background.tsx`
**Origen:** 21st.dev
**Técnica:** WebGL via `@paper-design/shaders-react` — GrainGradient con animación fluida

### Cuándo usarlo
- Marcas de lifestyle, moda, creatividad, food, wellness
- Cuando se necesita un gradiente orgánico animado único (no el típico CSS gradient)
- El grain (ruido) añade una textura premium que se siente "impresa"
- Paleta de colores vibrantes que se mezclan de forma suave

### Cuándo NO usarlo
- Proyectos con performance crítica en mobile (WebGL tiene costo en GPUs bajas)
- Cuando el fondo necesita ser una imagen (usar HERO-01)
- Dark monochromatic SaaS (usa HERO-02 o HERO-03 en su lugar)

### Dependencias
```bash
npm install @paper-design/shaders-react
```

### Props del componente GrainGradient

| Prop | Tipo | Default | Descripción |
|------|------|---------|-------------|
| `colors` | string[] | — | Array de colores HSL/HEX. Min 2, max ~5 |
| `colorBack` | string | `"hsl(0,0%,0%)"` | Color de fondo base detrás del gradiente |
| `softness` | number 0-1 | `0.76` | Suavidad de las transiciones entre colores |
| `intensity` | number 0-1 | `0.45` | Intensidad del gradiente (saturación visual) |
| `noise` | number 0-1 | `0` | Cantidad de grain/ruido de papel |
| `shape` | string | `"corners"` | Forma: `"corners"` \| `"center"` \| `"edges"` |
| `speed` | number | `1` | Velocidad de la animación |
| `scale` | number | `1` | Escala del gradiente |
| `rotation` | number | `0` | Rotación en grados |
| `style` | CSSProperties | — | Estilos del canvas (siempre pasar `height:"100%", width:"100%"`) |

### Paletas de color por industria

**Lifestyle / Wellness:**
```tsx
colors={["hsl(14, 100%, 57%)", "hsl(45, 100%, 51%)", "hsl(340, 82%, 52%)"]}
colorBack="hsl(20, 30%, 8%)"
```

**Moda / Lujo cálido:**
```tsx
colors={["hsl(30, 80%, 60%)", "hsl(350, 70%, 55%)", "hsl(280, 50%, 40%)"]}
colorBack="hsl(0, 0%, 5%)"
softness={0.85}
```

**Tech / Futurista:**
```tsx
colors={["hsl(220, 100%, 60%)", "hsl(280, 100%, 65%)", "hsl(180, 100%, 50%)"]}
colorBack="hsl(230, 30%, 5%)"
noise={0.15}
```

**Food / Gastro:**
```tsx
colors={["hsl(25, 90%, 55%)", "hsl(50, 95%, 60%)", "hsl(10, 85%, 50%)"]}
colorBack="hsl(20, 20%, 10%)"
shape="center"
```

### Estructura típica de uso
```tsx
// El componente está diseñado como fondo absoluto
// El contenido del hero va como sibling, NO como hijo
<main className="relative min-h-screen flex items-center justify-center overflow-hidden">
  <GradientBackground />                        {/* fondo absoluto */}
  <div className="absolute inset-0 -z-10 bg-black/20" />  {/* overlay opcional */}
  <section className="relative z-10 px-6">
    {/* contenido hero */}
  </section>
</main>
```

---

## HERO-05 — 3D Scroll Storytelling (Horizon)

**Archivo:** `horizon-hero-section.tsx`
**Origen:** 21st.dev
**Técnica:** Three.js full scene (starfield + nebula + mountains parallax) + GSAP ScrollTrigger + UnrealBloom post-processing

### Cuándo usarlo
- Proyectos de alto impacto donde la experiencia inmersiva ES el producto
- Agencias creativas, portafolios, startups con funding para justificar la carga
- Cuando hay 2-3 secciones de scroll con transiciones de cámara 3D
- El cliente dice explícitamente "quiero algo que impacte"

### Cuándo NO usarlo
- Performance es prioridad (Three.js + EffectComposer es pesado)
- Proyecto con mucho contenido de texto (el canvas compite con la legibilidad)
- Mobile como plataforma principal (Three.js en mobile consume batería rápido)
- Timeline ajustado (este componente necesita CSS custom adicional)

### Dependencias
```bash
npm install three gsap
npm install --save-dev @types/three
```

### CSS custom requerido
Este componente usa clases CSS que NO están en Tailwind. Agregar a globals.css:
```css
.hero-container {
  position: relative;
  height: 300vh; /* 3 secciones de scroll */
  overflow: hidden;
}

.hero-canvas {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  z-index: 0;
}

.hero-content {
  position: fixed;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  z-index: 10;
  text-align: center;
  pointer-events: none;
}

.hero-title {
  font-size: clamp(4rem, 12vw, 12rem);
  font-weight: 900;
  color: white;
  letter-spacing: -0.02em;
  line-height: 0.9;
  margin: 0;
}

.hero-subtitle {
  font-size: clamp(1rem, 2vw, 1.5rem);
  color: rgba(255,255,255,0.6);
  margin-top: 1.5rem;
  line-height: 1.6;
}

.side-menu {
  position: fixed;
  left: 2rem;
  top: 50%;
  transform: translateY(-50%);
  z-index: 20;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 1rem;
}

.menu-icon span {
  display: block;
  width: 24px;
  height: 2px;
  background: white;
  margin: 4px 0;
}

.vertical-text {
  writing-mode: vertical-rl;
  color: rgba(255,255,255,0.4);
  font-size: 0.75rem;
  letter-spacing: 0.2em;
  font-weight: 600;
}

.scroll-progress {
  position: fixed;
  bottom: 2rem;
  left: 50%;
  transform: translateX(-50%);
  z-index: 20;
  display: flex;
  align-items: center;
  gap: 1rem;
}

.scroll-text {
  color: rgba(255,255,255,0.4);
  font-size: 0.75rem;
  letter-spacing: 0.2em;
}

.progress-track {
  width: 120px;
  height: 1px;
  background: rgba(255,255,255,0.2);
}

.progress-fill {
  height: 100%;
  background: white;
  transition: width 0.1s linear;
}

.section-counter {
  color: rgba(255,255,255,0.4);
  font-size: 0.75rem;
  letter-spacing: 0.1em;
}

.scroll-sections {
  position: relative;
  z-index: 5;
}

.content-section {
  height: 100vh;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  text-align: center;
  pointer-events: none;
}
```

### Variables de adaptación

Este componente tiene la lógica hardcoded. Las adaptaciones más comunes:

**Cambiar los textos de secciones:**
```tsx
// En el componente, buscar el objeto `titles` y `subtitles`
const titles = {
  0: 'TU MARCA',
  1: 'TU PROPUESTA',
  2: 'TU CTA'
};
```

**Cambiar los colores del starfield:**
```glsl
// En createStarField(), modificar la lógica de colorChoice:
color.setHSL(0.75, 0.5, 0.8);  // violeta
color.setHSL(0.08, 0.5, 0.8);  // naranja cálido
color.setHSL(0.6, 0.5, 0.8);   // azul
```

**Cambiar los colores de la nebulosa:**
```tsx
// En createNebula():
color1: { value: new THREE.Color(0x0033ff) }  // cambiar hex
color2: { value: new THREE.Color(0xff0066) }  // cambiar hex
```

**Cambiar posiciones de cámara por sección:**
```tsx
const cameraPositions = [
  { x: 0, y: 30, z: 300 },   // Sección inicial
  { x: 0, y: 40, z: -50 },   // Sección media
  { x: 0, y: 50, z: -700 }   // Sección final
];
```

**Ajustar la intensidad del bloom:**
```tsx
const bloomPass = new UnrealBloomPass(
  new THREE.Vector2(window.innerWidth, window.innerHeight),
  0.8,   // strength — bajar para efecto más sutil
  0.4,   // radius
  0.85   // threshold
);
```

### Notas de performance
- Usar `renderer.setPixelRatio(Math.min(window.devicePixelRatio, 1.5))` en lugar de `2` para mobile
- Considerar lazy loading del componente: `const HorizonHero = dynamic(() => import(...), { ssr: false })`
- El EffectComposer duplica el render pass — considerar desactivar bloom en mobile
