# Cards — Template Library

5 cards listos para usar. Todos de 21st.dev, documentados con IDs, cuándo usar, dependencias y variables de adaptación.

---

## Tabla de selección rápida

| ID | Nombre | Técnica | Impacto | Performance | Ideal para |
|----|--------|---------|---------|-------------|------------|
| CARD-01 | Spotlight Glow Card | Pointer tracking + radial gradient CSS | ★★★★☆ | ★★★★★ | Features, pricing, services con hover mágico |
| CARD-02 | Flip Card 3D | CSS 3D transform + backface-visibility | ★★★☆☆ | ★★★★★ | Portfolio, servicios con info en dos capas |
| CARD-03 | Animated Chart Card | SVG bar chart + hover reveal layers | ★★★★☆ | ★★★★★ | Dashboards, analytics, SaaS con métricas |
| CARD-04 | Moving Dot Stats Card | CSS animation + counter JS | ★★★☆☆ | ★★★★★ | Social proof, estadísticas, números de impacto |
| CARD-05 | Fan Card Stack | Framer Motion + spring + drag + fan 3D | ★★★★★ | ★★★☆☆ | Portfolios, galerías, showcases de productos |

**Árbol de decisión rápido:**
```
¿Features / pricing section?          → CARD-01
¿Dos capas de info (preview + detalle)? → CARD-02
¿Dashboard / métricas / SaaS?         → CARD-03
¿Número de impacto / social proof?    → CARD-04
¿Galería / portfolio / showcase?      → CARD-05
```

---

## CARD-01 — Spotlight Glow Card

**Archivo:** `spotlight-card.tsx`
**Origen:** 21st.dev
**Técnica:** CSS custom properties + `document.pointermove` global → radial gradient spotlight que sigue el cursor en todas las cards simultáneamente

### Cuándo usarlo
- Features sections, pricing cards, service cards
- Cuando el hover debe sentirse "mágico" y responsivo al cursor
- Grids de 3 o más cards donde el efecto se multiplica
- Dark backgrounds (el glow brilla más sobre oscuro)

### Cuándo NO usarlo
- Layouts con una sola card (el efecto pierde impacto)
- Móvil-first (pointer events no disparan en touch)
- Cuando el contenido de la card es muy denso (el spotlight distrae)

### Dependencias
```bash
# Sin dependencias externas — solo React
# No requiere cn utility
```

### Props

| Prop | Tipo | Default | Descripción |
|------|------|---------|-------------|
| `children` | ReactNode | — | Contenido de la card |
| `className` | string | `""` | Clases adicionales |
| `glowColor` | `'blue' \| 'purple' \| 'green' \| 'red' \| 'orange'` | `'blue'` | Color del glow |
| `size` | `'sm' \| 'md' \| 'lg'` | `'md'` | Tamaño predefinido |
| `width` | string \| number | — | Ancho custom (px o string CSS) |
| `height` | string \| number | — | Alto custom |
| `customSize` | boolean | `false` | Si true, ignora `size` y usa `width`/`height`/`className` |

### Valores de tamaño predefinidos
```
sm → w-48 h-64   (192×256px)
md → w-64 h-80   (256×320px)
lg → w-80 h-96   (320×384px)
```

### Colores de glow por paleta de marca
```tsx
// Dark SaaS / tech
glowColor="blue"    // hue 220 — índigo-azul

// Agencia creativa / bold
glowColor="purple"  // hue 280 — violeta

// Biotech / salud / eco
glowColor="green"   // hue 120 — verde

// Urgencia / alerta / energy drinks
glowColor="red"     // hue 0 — rojo

// Lifestyle / food / cálido
glowColor="orange"  // hue 30 — naranja
```

### Agregar colores custom
El componente usa `--base` (hue inicial) y `--spread` (dispersión). Para colores fuera del mapa:
```tsx
// Editar glowColorMap en el componente:
const glowColorMap = {
  cyan:   { base: 190, spread: 180 },
  gold:   { base: 45,  spread: 120 },
  pink:   { base: 320, spread: 200 },
  // ...
};
```

### Estructura típica de uso
```tsx
// Grid de features con glow
<div className="grid grid-cols-3 gap-6">
  <GlowCard glowColor="purple" customSize className="h-64 w-full p-6">
    <h3>Feature A</h3>
    <p>Descripción...</p>
  </GlowCard>
  <GlowCard glowColor="purple" customSize className="h-64 w-full p-6">
    {/* ... */}
  </GlowCard>
</div>
```

### Nota importante
El listener de `pointermove` se agrega al `document`, no al elemento. Esto significa que **todas las GlowCards en la página reaccionan al mismo cursor** — es el efecto deseado. Si hay múltiples secciones con GlowCards, el glow es coherente y continuo.

---

## CARD-02 — Flip Card 3D

**Archivo:** `flipping-card.tsx`
**Origen:** 21st.dev
**Técnica:** CSS 3D con `perspective:1000px` + `rotateY(180deg)` on hover + `backface-visibility:hidden` en ambas caras

### Cuándo usarlo
- Portfolio de proyectos (front: imagen/preview, back: descripción + CTA)
- Servicios con descripción larga (front: nombre + ícono, back: detalle)
- Features interactivas donde el usuario quiere explorar
- Team members (front: foto, back: bio + links)

### Cuándo NO usarlo
- Listas de productos con info que debe ser visible sin hover
- Mobile como plataforma principal (hover no existe en touch)
- Cuando hay más de 2 capas de información (usar modal en su lugar)

### Dependencias
```bash
# Solo cn utility de shadcn/ui
# @/lib/utils con función cn()
```

### Props

| Prop | Tipo | Default | Descripción |
|------|------|---------|-------------|
| `frontContent` | ReactNode | — | Cara frontal de la card |
| `backContent` | ReactNode | — | Cara trasera (visible en hover) |
| `height` | number | `300` | Alto en px |
| `width` | number | `350` | Ancho en px |
| `className` | string | — | Clases adicionales |

### Patrones de contenido frecuentes

**Portfolio / proyectos:**
```tsx
<FlippingCard
  width={300} height={380}
  frontContent={
    <div className="h-full flex flex-col">
      <img src={project.thumbnail} className="h-48 w-full object-cover rounded-t-xl" />
      <div className="p-4">
        <h3 className="font-bold">{project.name}</h3>
        <p className="text-sm text-muted-foreground">{project.tagline}</p>
      </div>
    </div>
  }
  backContent={
    <div className="h-full flex flex-col items-center justify-center p-6 gap-4">
      <p className="text-sm text-center text-muted-foreground">{project.description}</p>
      <div className="flex gap-2">
        {project.stack.map(tech => <Badge key={tech}>{tech}</Badge>)}
      </div>
      <a href={project.url} className="btn-primary">Ver proyecto</a>
    </div>
  }
/>
```

**Team members:**
```tsx
frontContent={<img src={person.photo} className="h-full w-full object-cover" />}
backContent={
  <div className="flex flex-col items-center justify-center h-full p-6 text-center gap-3">
    <h3>{person.name}</h3>
    <p className="text-sm text-muted-foreground">{person.role}</p>
    <p className="text-xs">{person.bio}</p>
    <div className="flex gap-3">{/* social icons */}</div>
  </div>
}
```

### Personalizar la velocidad del flip
```tsx
// En el componente, la clase de transición es:
"transition-all duration-700"
// Cambiar duration-700 por duration-500 (más rápido) o duration-1000 (más dramático)
```

---

## CARD-03 — Animated Chart Card

**Archivo:** `animated-card-chart.tsx`
**Origen:** 21st.dev
**Técnica:** SVG bar chart con transiciones CSS en hover + sistema de capas que se revelan con translate-y + grid de fondo + gradiente radial + estado hover con `group-hover/animated-card`

### Cuándo usarlo
- Dashboards con KPIs en cards
- SaaS onboarding (mostrar el tipo de datos que verá el usuario)
- Secciones de features de herramientas analytics
- Pricing sections con diferencial de datos/reportes

### Cuándo NO usarlo
- Cuando los datos del chart son dinámicos (este chart es visual/decorativo)
- Si se necesita un chart interactivo real (usar Recharts/Chart.js)
- Marcas con identidad light y cálida (el chart se ve mejor en dark)

### Dependencias
```bash
npm install clsx tailwind-merge
```
El componente incluye su propia función `cn()` — si el proyecto ya tiene `@/lib/utils`, se puede eliminar la interna.

### Componentes exportados

| Componente | Función |
|-----------|---------|
| `AnimatedCard` | Wrapper con dimensiones 356px y overflow hidden |
| `CardVisual` | Área superior del chart (180px height) |
| `Visual3` | El chart animado con sus capas |
| `CardBody` | Área inferior con borde y padding |
| `CardTitle` | Heading del card |
| `CardDescription` | Subtítulo/descripción |

### Props de Visual3

| Prop | Tipo | Default | Descripción |
|------|------|---------|-------------|
| `mainColor` | string | `"#8b5cf6"` | Color principal de las barras |
| `secondaryColor` | string | `"#fbbf24"` | Color secundario (barras alternadas en hover) |
| `gridColor` | string | `"#80808015"` | Color de la grilla de fondo |

### Paletas por tipo de marca
```tsx
// SaaS violeta (dark)
<Visual3 mainColor="#8b5cf6" secondaryColor="#ec4899" gridColor="#ffffff10" />

// Dashboard azul corporativo
<Visual3 mainColor="#3b82f6" secondaryColor="#06b6d4" gridColor="#1e3a5f20" />

// Analytics naranja/energía
<Visual3 mainColor="#f97316" secondaryColor="#eab308" gridColor="#80808015" />

// Fintech verde
<Visual3 mainColor="#22c55e" secondaryColor="#84cc16" gridColor="#052e1615" />
```

### Uso en grid de features
```tsx
// 3 cards con diferentes colores = muy impactante en sección features
<div className="grid grid-cols-3 gap-6">
  <AnimatedCard>
    <CardVisual><Visual3 mainColor="#8b5cf6" secondaryColor="#ec4899" /></CardVisual>
    <CardBody>
      <CardTitle>Revenue Analytics</CardTitle>
      <CardDescription>Track growth in real-time</CardDescription>
    </CardBody>
  </AnimatedCard>
  {/* ... */}
</div>
```

### Cambiar el tamaño del card
El componente tiene `w-[356px]` hardcoded. Para hacerlo responsive:
```tsx
// En AnimatedCard, reemplazar className:
"group/animated-card relative w-full overflow-hidden rounded-xl ..."
// En CardVisual:
"h-[180px] w-full overflow-hidden"
```

---

## CARD-04 — Moving Dot Stats Card

**Archivo:** `moving-dot-card.tsx`
**Origen:** 21st.dev
**Técnica:** CSS animation `moveDot` (punto que recorre el perímetro) + contador animado con `setInterval` + clases CSS custom (`.outer`, `.dot`, `.card`, `.ray`, `.text`, `.label`, `.line`)

### Cuándo usarlo
- Secciones de estadísticas / números de impacto ("777k usuarios", "2M de vistas")
- Social proof con números animados
- Above the fold en landing pages de producto
- Hero sections con métricas como prueba social

### Cuándo NO usarlo
- Cuando el número no es impresionante (la animación amplifica, no crea impresión)
- Múltiples instancias con números similares (perder el efecto wow)
- Contextos donde la animación continua distrae del copy principal

### Dependencias
```bash
# Sin dependencias externas
```

### Props

| Prop | Tipo | Default | Descripción |
|------|------|---------|-------------|
| `target` | number | `777000` | Número final del contador |
| `duration` | number | `2000` | Duración de la animación en ms |

### CSS custom OBLIGATORIO
Este componente usa clases CSS que no están en Tailwind. **Sin este CSS, el componente no renderiza correctamente.**

Agregar a `globals.css` o crear `moving-dot-card.css`:

```css
/* En globals.css, ADEMÁS del keyframe moveDot que ya está en index.css */

.outer {
  position: relative;
  width: 200px;
  height: 200px;
}

.dot {
  position: absolute;
  top: 10%;
  right: 10%;
  width: 12px;
  height: 12px;
  border-radius: 50%;
  background: #fff;
  box-shadow: 0 0 8px 2px rgba(255,255,255,0.6);
  animation: moveDot 4s linear infinite;
  z-index: 10;
}

.card {
  position: absolute;
  inset: 0;
  background: linear-gradient(135deg, #1a1a2e 0%, #16213e 50%, #0f3460 100%);
  border-radius: 16px;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  overflow: hidden;
}

.ray {
  position: absolute;
  top: 50%;
  left: 50%;
  width: 200%;
  height: 200%;
  background: conic-gradient(from 0deg, transparent 0%, rgba(255,255,255,0.03) 50%, transparent 100%);
  transform: translate(-50%, -50%);
  animation: rotateSlow 8s linear infinite;
}

.text {
  font-size: 2.5rem;
  font-weight: 800;
  color: #fff;
  z-index: 5;
  letter-spacing: -0.02em;
}

.label {
  font-size: 0.75rem;
  font-weight: 600;
  color: rgba(255,255,255,0.5);
  text-transform: uppercase;
  letter-spacing: 0.15em;
  z-index: 5;
  margin-top: 0.25rem;
}

.line {
  position: absolute;
  background: rgba(255,255,255,0.15);
}

.topl    { top: 0;    left: 10%;  right: 10%; height: 1px; }
.bottoml { bottom: 0; left: 10%;  right: 10%; height: 1px; }
.leftl   { left: 0;   top: 10%;   bottom: 10%; width: 1px; }
.rightl  { right: 0;  top: 10%;   bottom: 10%; width: 1px; }

@keyframes rotateSlow {
  from { transform: translate(-50%, -50%) rotate(0deg); }
  to   { transform: translate(-50%, -50%) rotate(360deg); }
}
```

### Keyframe (en index.css / globals.css)
```css
@keyframes moveDot {
  0%, 100% { top: 10%; right: 10%; }
  25%      { top: 10%; right: calc(100% - 35px); }
  50%      { top: calc(100% - 30px); right: calc(100% - 35px); }
  75%      { top: calc(100% - 30px); right: 10%; }
}
```

### Uso en sección de estadísticas
```tsx
// Tres stats en fila
<div className="flex gap-8 justify-center">
  <DotCard target={2400000} duration={2500} />  {/* "2.4M" */}
  <DotCard target={98000} duration={2000} />     {/* "98k" */}
  <DotCard target={500} duration={1500} />       {/* "500" */}
</div>
```

### Personalización de colores del card
Para cambiar el gradiente de fondo, editar `.card` en el CSS:
```css
/* Violeta SaaS */
.card { background: linear-gradient(135deg, #0f0a2e 0%, #1e1060 50%, #3b1db0 100%); }

/* Verde crypto */
.card { background: linear-gradient(135deg, #052e16 0%, #14532d 50%, #166534 100%); }

/* Neutro dark luxury */
.card { background: linear-gradient(135deg, #0a0a0a 0%, #1a1a1a 50%, #111 100%); }
```

---

## CARD-05 — Fan Card Stack (Draggable)

**Archivo:** `card-stack.tsx`
**Origen:** 21st.dev
**Técnica:** Framer Motion `AnimatePresence` + spring animations + drag gesture (swipe) + fan layout con `rotateZ` + `perspective` 3D + autoplay opcional

### Cuándo usarlo
- Portfolio de proyectos / trabajos (el más natural)
- Galería de productos de alta gama
- Showcases de casos de estudio
- Testimonios con imagen de cliente
- Cualquier colección de 3-7 items donde el scroll no es suficiente

### Cuándo NO usarlo
- Más de 8 items (el fan pierde claridad)
- Listas de texto puro sin imagen (el impacto viene de las imágenes)
- Mobile como plataforma principal en espacio reducido (las cards se superponen demasiado)
- Cuando todos los items necesitan ser visibles simultáneamente

### Dependencias
```bash
npm install framer-motion lucide-react
# next ya debería estar instalado en Next.js projects
```

### Props principales

| Prop | Tipo | Default | Descripción |
|------|------|---------|-------------|
| `items` | `CardStackItem[]` | — | Array de items (ver tipo abajo) |
| `initialIndex` | number | `0` | Index activo en mount |
| `cardWidth` | number | `520` | Ancho de cada card en px |
| `cardHeight` | number | `320` | Alto de cada card en px |
| `maxVisible` | number | `7` | Cuántas cards son visibles en el fan |
| `overlap` | number | `0.48` | Solapamiento entre cards (0-0.8) |
| `spreadDeg` | number | `48` | Ángulo total del abanico en grados |
| `loop` | boolean | `true` | Navegación circular |
| `autoAdvance` | boolean | `false` | Auto-play |
| `intervalMs` | number | `2800` | Intervalo de auto-play en ms |
| `pauseOnHover` | boolean | `true` | Pausar auto-play en hover |
| `showDots` | boolean | `true` | Mostrar dots de navegación |
| `renderCard` | function | — | Renderer custom para cada card |
| `onChangeIndex` | function | — | Callback cuando cambia el index activo |

### Tipo CardStackItem
```ts
type CardStackItem = {
  id: string | number;
  title: string;
  description?: string;
  imageSrc?: string;
  href?: string;         // Abre link desde el dot de navegación
  ctaLabel?: string;
  tag?: string;
};
```

### Configuraciones visuales frecuentes

**Fan compacto (mobile-friendly):**
```tsx
<CardStack
  items={items}
  cardWidth={320}
  cardHeight={240}
  maxVisible={5}
  spreadDeg={36}
  overlap={0.55}
/>
```

**Fan dramático / impactante:**
```tsx
<CardStack
  items={items}
  cardWidth={580}
  cardHeight={380}
  maxVisible={7}
  spreadDeg={60}
  depthPx={200}
  tiltXDeg={18}
  activeLiftPx={35}
  activeScale={1.06}
/>
```

**Minimalista / apilado:**
```tsx
<CardStack
  items={items}
  cardWidth={400}
  cardHeight={300}
  spreadDeg={20}
  overlap={0.7}
  depthPx={80}
  tiltXDeg={6}
/>
```

### Custom renderCard
Para contenido diferente a imagen + texto:
```tsx
<CardStack
  items={testimonials}
  renderCard={(item, { active }) => (
    <div className={cn(
      "h-full w-full p-8 flex flex-col justify-between",
      "bg-gradient-to-br from-zinc-900 to-zinc-800",
      active && "ring-2 ring-violet-500"
    )}>
      <blockquote className="text-white text-lg italic">
        "{item.quote}"
      </blockquote>
      <div className="flex items-center gap-3">
        <img src={item.avatar} className="h-10 w-10 rounded-full" />
        <div>
          <p className="text-white font-semibold">{item.name}</p>
          <p className="text-zinc-400 text-sm">{item.role}</p>
        </div>
      </div>
    </div>
  )}
/>
```

### Gestos soportados
- **Click** en card inactiva → activa esa card
- **Drag horizontal** en card activa → swipe izquierda/derecha
- **Arrow keys** → navegación con teclado (cuando el contenedor tiene foco)
- **Auto-advance** → pausa en hover automáticamente

### Nota sobre Next.js Link
El componente usa `next/link` para los hrefs del dot de navegación. En proyectos sin Next.js, reemplazar:
```tsx
// Reemplazar import:
import Link from "next/link";
// Por:
const Link = ({ href, children, ...props }) => <a href={href} {...props}>{children}</a>;
```
