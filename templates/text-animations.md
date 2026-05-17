# Text Animations — Template Library

3 animaciones de texto listas para usar. Todas de 21st.dev, documentadas con IDs, cuándo usar, dependencias y variables de adaptación.

---

## Tabla de selección rápida

| ID | Nombre | Técnica | Impacto | Performance | Ideal para |
|----|--------|---------|---------|-------------|------------|
| TEXT-01 | Animated SVG Underline | Framer Motion pathLength + SVG bezier | ★★★☆☆ | ★★★★★ | Headlines de sección. Énfasis elegante sobre palabras clave. |
| TEXT-02 | Text Effect (Multi-preset) | Framer Motion stagger por char/word/line | ★★★★☆ | ★★★★☆ | Hero headlines, reveals de texto, cualquier texto de impacto. |
| TEXT-03 | Shimmer Text | backgroundPositionX + gradient clip-text | ★★★★☆ | ★★★★★ | Badges, taglines, "Introducing...", highlights de marca. |

**Árbol de decisión rápido:**
```
¿Subrayado animado bajo una palabra?          → TEXT-01
¿Hero headline que aparece letra a letra?     → TEXT-02 (preset blur o slide)
¿Texto con efecto shimmer/brillo continuo?    → TEXT-03
¿Texto que entra con trigger en scroll?       → TEXT-02 (trigger prop)
¿Animación de salida + entrada (loop)?        → TEXT-02 (TextEffectWithExit)
```

---

## TEXT-01 — Animated SVG Underline

**Archivo:** `animated-underline-text-one.tsx`
**Origen:** 21st.dev
**Técnica:** Framer Motion `pathLength` 0→1 dibuja el SVG underline al montar + `d` path ondula en hover con bezier cuadrática

### Cuándo usarlo
- Headline principal de sección donde una palabra clave merece énfasis visual
- Taglines de marca ("Tu negocio, *elevado*")
- Títulos de features donde el subrayado refuerza el beneficio
- Cuando se necesita un detalle premium sin animación pesada

### Cuándo NO usarlo
- Textos largos o párrafos (funciona solo en headlines cortas)
- Cuando el diseño ya tiene mucha decoración (compite)
- Mobile donde el SVG puede desalinearse si el texto hace wrap

### Dependencias
```bash
npm install framer-motion
```

### Props

| Prop | Tipo | Default | Descripción |
|------|------|---------|-------------|
| `text` | string | — | El texto del headline |
| `textClassName` | string | `"text-4xl font-bold text-center"` | Clases del `<h1>` |
| `underlineClassName` | string | — | Clases del SVG |
| `underlinePath` | string | `"M 0,10 Q 75,0 150,10 Q 225,20 300,10"` | Path SVG en reposo |
| `underlineHoverPath` | string | `"M 0,10 Q 75,20 150,10 Q 225,0 300,10"` | Path SVG en hover (ondulación invertida) |
| `underlineDuration` | number | `1.5` | Duración del draw animation en segundos |

### Personalización del path SVG
El viewBox es `0 0 300 20`. Los paths son curvas bezier cuadráticas (`Q`):
```
M 0,10          → start point (izquierda, centro vertical)
Q 75,0 150,10   → primera curva (pico arriba a la mitad)
Q 225,20 300,10 → segunda curva (pico abajo al final)
```

**Variaciones de path:**
```tsx
// Línea recta simple
underlinePath="M 0,10 L 300,10"
underlineHoverPath="M 0,10 Q 150,0 300,10"

// Onda suave
underlinePath="M 0,10 Q 150,5 300,10"
underlineHoverPath="M 0,10 Q 150,15 300,10"

// Onda pronunciada
underlinePath="M 0,10 Q 75,0 150,10 Q 225,20 300,10"
underlineHoverPath="M 0,10 Q 75,20 150,10 Q 225,0 300,10"

// Zig-zag
underlinePath="M 0,5 L 75,15 L 150,5 L 225,15 L 300,5"
underlineHoverPath="M 0,15 L 75,5 L 150,15 L 225,5 L 300,15"
```

### Color del underline
El SVG usa `stroke="currentColor"` — hereda el color del texto. Para un color diferente:
```tsx
<AnimatedText
  text="Tu headline aquí"
  underlineClassName="text-violet-500"  // o cualquier color Tailwind
  textClassName="text-5xl font-black"
/>
```

### Uso en headline con palabra destacada
El componente anima TODO el texto. Para subrayar solo UNA palabra:
```tsx
// Usar dos elementos: texto normal + AnimatedText solo para la palabra
<h2 className="text-5xl font-bold">
  Diseño web que{" "}
  <AnimatedText
    text="convierte"
    textClassName="text-5xl font-bold inline"
    underlineClassName="text-violet-500"
  />
</h2>
```

### Velocidad de animación
```tsx
underlineDuration={0.8}   // rápido y snappy
underlineDuration={1.5}   // default — fluido
underlineDuration={2.5}   // dramático y lento
```

---

## TEXT-02 — Text Effect (Multi-preset)

**Archivo:** `text-effect.tsx`
**Origen:** 21st.dev (Motion Primitives)
**Técnica:** Framer Motion `AnimatePresence` + stagger configurable por `char` / `word` / `line` + 5 presets listos + soporte para variantes custom + `trigger` prop para activar/desactivar + exit animation

### Cuándo usarlo
- Hero headlines que aparecen al cargar la página
- Texto que se revela al entrar en viewport (con IntersectionObserver)
- Titulares que necesitan personalidad: letra a letra, blur, slide
- Cualquier texto de impacto que no debe aparecer "de golpe"
- Efectos con entrada Y salida (toggle con `trigger`)

### Cuándo NO usarlo
- Textos largos de más de 20 palabras (el stagger se hace muy lento)
- Body copy o párrafos informativos (reservar para headlines)
- Cuando el usuario puede tener `prefers-reduced-motion` activo sin fallback

### Dependencias
```bash
npm install framer-motion
```

### Props

| Prop | Tipo | Default | Descripción |
|------|------|---------|-------------|
| `children` | string | — | El texto a animar (solo string, no JSX) |
| `per` | `'char' \| 'word' \| 'line'` | `'word'` | Granularidad del stagger |
| `as` | keyof JSX | `'p'` | Tag HTML del wrapper |
| `preset` | PresetType | — | Preset predefinido (ver abajo) |
| `variants` | `{container, item}` | — | Variantes custom de Framer Motion |
| `className` | string | — | Clases del wrapper |
| `delay` | number | `0` | Delay inicial antes de comenzar |
| `trigger` | boolean | `true` | Controla si el texto es visible |
| `onAnimationComplete` | function | — | Callback al terminar la animación |
| `segmentWrapperClassName` | string | — | Clases del wrapper de cada segmento |

### Presets disponibles

| Preset | Efecto |
|--------|--------|
| `blur` | Cada segmento entra desde blur(12px) a nítido |
| `slide` | Cada segmento sube desde y:20 a y:0 con fade |
| `scale` | Cada segmento escala de 0 a 1 con fade |
| `fade` | Fade in simple, staggered |
| `shake` | Cada segmento tiembla al entrar (x oscila) |

### Ejemplos de uso

**Hero headline con blur por carácter:**
```tsx
<TextEffect per="char" preset="blur" as="h1" className="text-7xl font-black">
  El futuro del diseño
</TextEffect>
```

**Slide por palabra con delay:**
```tsx
<TextEffect per="word" preset="slide" delay={0.3} as="h2" className="text-5xl">
  Convierte visitantes en clientes
</TextEffect>
```

**Múltiples líneas con reveal escalonado:**
```tsx
<div className="flex flex-col">
  <TextEffect per="char" delay={0} preset="blur" className="text-6xl font-black">
    Diseñamos
  </TextEffect>
  <TextEffect per="char" delay={0.8} preset="blur" className="text-6xl font-black">
    tu presencia
  </TextEffect>
  <TextEffect per="char" delay={1.6} preset="blur" className="text-6xl font-black text-violet-500">
    digital
  </TextEffect>
</div>
```

**Texto con trigger en scroll (con IntersectionObserver):**
```tsx
const [visible, setVisible] = useState(false);
const ref = useRef(null);

useEffect(() => {
  const observer = new IntersectionObserver(
    ([entry]) => { if (entry.isIntersecting) setVisible(true); },
    { threshold: 0.3 }
  );
  if (ref.current) observer.observe(ref.current);
  return () => observer.disconnect();
}, []);

<div ref={ref}>
  <TextEffect per="word" preset="slide" trigger={visible}>
    Texto que aparece al hacer scroll
  </TextEffect>
</div>
```

**Loop entrada/salida (TextEffectWithExit pattern):**
```tsx
const [trigger, setTrigger] = useState(true);

useEffect(() => {
  const interval = setInterval(() => setTrigger(p => !p), 2500);
  return () => clearInterval(interval);
}, []);

const blurSlideVariants = {
  container: {
    hidden: { opacity: 0 },
    visible: { opacity: 1, transition: { staggerChildren: 0.01 } },
    exit: { transition: { staggerChildren: 0.01, staggerDirection: 1 } },
  },
  item: {
    hidden: { opacity: 0, filter: 'blur(10px)', y: 0 },
    visible: { opacity: 1, y: 0, filter: 'blur(0px)', transition: { duration: 0.4 } },
    exit: { opacity: 0, y: -30, filter: 'blur(10px)', transition: { duration: 0.4 } },
  },
};

<TextEffect per="char" variants={blurSlideVariants} trigger={trigger} className="inline-flex">
  Texto que entra y sale en loop
</TextEffect>
```

### Velocidad del stagger
Los defaults son: `char: 0.03s` | `word: 0.05s` | `line: 0.1s`. Para override, usar `variants.container`:
```tsx
variants={{
  container: {
    hidden: { opacity: 0 },
    visible: {
      opacity: 1,
      transition: { staggerChildren: 0.02 },  // más rápido
    },
  },
  item: presets.blur.item,  // reusar preset
}}
```

---

## TEXT-03 — Shimmer Text

**Archivo:** `shimmer-text.tsx`
**Origen:** 21st.dev
**Técnica:** `backgroundPositionX` animado con Framer Motion + CSS `background-clip: text` + gradient shimmer que se desplaza continuamente sobre el texto. Light/dark aware (`--shimmer-contrast`).

### Cuándo usarlo
- Badges / eyebrows sobre headlines ("Nuevo", "Beta", "Introducing...")
- Taglines de marca que necesitan brillar sutilmente
- Headlines de producto en lanzamientos
- Cualquier texto que necesite comunicar "premium" sin ser gritón

### Cuándo NO usarlo
- Body copy o textos largos (el shimmer pierde legibilidad)
- Textos pequeños < 14px (el gradiente se pierde)
- Cuando el background no es sólido (background-clip:text puede fallar sobre imágenes/gradientes)

### Dependencias
```bash
npm install motion
# Nota: este componente importa desde "motion/react" (no "framer-motion")
# motion es el nuevo nombre del paquete — ambos son compatibles
# Si el proyecto usa framer-motion, cambiar el import:
# import { motion } from "framer-motion"
```

### Props

| Prop | Tipo | Default | Descripción |
|------|------|---------|-------------|
| `children` | ReactNode | — | Texto a mostrar |
| `className` | string | — | Clases adicionales (tamaño, peso, tracking) |
| `variant` | Variant | `'default'` | Color del texto (ver tabla abajo) |
| `duration` | number | `1.5` | Duración de cada pasada del shimmer |
| `delay` | number | `1.5` | Delay inicial antes de la primera pasada |

### Variantes de color disponibles

| Variant | Light | Dark |
|---------|-------|------|
| `default` | color heredado | color heredado |
| `violet` | `text-violet-600` | `text-violet-400` |
| `blue` | `text-blue-600` | `text-blue-400` |
| `cyan` | `text-cyan-600` | `text-cyan-400` |
| `emerald` | `text-emerald-600` | `text-emerald-400` |
| `rose` | `text-rose-600` | `text-rose-400` |
| `amber` | `text-amber-600` | `text-amber-400` |
| `purple` | `text-purple-600` | `text-purple-400` |
| `fuchsia` | `text-fuchsia-600` | `text-fuchsia-400` |
| `sky` | `text-sky-600` | `text-sky-400` |
| + 10 más | ... | ... |

### Ejemplos de uso

**Badge / eyebrow sobre hero:**
```tsx
<ShimmerText
  className="text-sm font-semibold uppercase tracking-widest"
  variant="violet"
  duration={2}
  delay={0.5}
>
  Introducing v2.0
</ShimmerText>
```

**Headline de lanzamiento:**
```tsx
<ShimmerText
  className="text-6xl font-black tracking-tight"
  duration={1.5}
  delay={1}
>
  El futuro es ahora
</ShimmerText>
```

**Con variante default (hereda color del padre):**
```tsx
<div className="text-violet-500">
  <ShimmerText className="text-4xl font-bold">
    Premium by design
  </ShimmerText>
</div>
```

### Ajustar el contraste del shimmer
El shimmer usa `--shimmer-contrast` como CSS custom property:
```tsx
// En el componente, cambiar los valores de la variable:
"[--shimmer-contrast:rgba(255,255,255,0.6)]"   // light (default)
"dark:[--shimmer-contrast:rgba(0,0,0,0.5)]"    // dark (default)

// Para shimmer más pronunciado:
"[--shimmer-contrast:rgba(255,255,255,0.9)]"

// Para shimmer más sutil:
"[--shimmer-contrast:rgba(255,255,255,0.3)]"
```

### Nota de compatibilidad: `motion` vs `framer-motion`
Este componente importa `from "motion/react"` (el paquete `motion`, sucesor de `framer-motion`). Si el proyecto ya usa `framer-motion`:
```tsx
// Cambiar en el componente:
import { motion } from "framer-motion"  // en lugar de "motion/react"
```
Ambos son API-compatibles. No cambiar ninguna otra cosa.
