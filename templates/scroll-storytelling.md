# Scroll Storytelling — Template Library

5 componentes listos + 1 build spec. Documentados con IDs, cuándo usar, dependencias y variables de adaptación.

---

## Tabla de selección rápida

| ID | Nombre | Técnica | Impacto | Performance | Ideal para |
|----|--------|---------|---------|-------------|------------|
| SCROLL-01 | Text Reveal by Word | Framer Motion useScroll + opacity por palabra | ★★★★☆ | ★★★★★ | Manifiestos, misión, copy de impacto |
| SCROLL-02 | Container Scroll (3D Tilt) | Framer Motion rotateX + scale en scroll | ★★★★☆ | ★★★★☆ | Product showcase, app screenshots |
| SCROLL-03 | Scroll Expansion Hero | Expansión de media (video/imagen) al scrollear | ★★★★★ | ★★★☆☆ | Landing heroes, film/editorial, portfolios |
| SCROLL-04 | Zoom Parallax | Framer Motion scale multi-capa al scrollear | ★★★★★ | ★★★☆☆ | Galerías de imagen, portafolios creativos |
| SCROLL-05 | Multi-Layer Parallax | GSAP + ScrollTrigger + Lenis — capas independientes | ★★★★★ | ★★★☆☆ | Escenas naturales, profundidad cinemática |
| SCROLL-06 | FX Slider (build spec) | Clip-path + sonido + 3 columnas — construcción custom | ★★★★★ | ★★★☆☆ | Presentaciones premium, portfolios de lujo |

**Árbol de decisión rápido:**
```
¿Texto que se revela palabra a palabra?       → SCROLL-01
¿Screenshot/app que se inclina en scroll?     → SCROLL-02
¿Video/imagen que se expande full screen?     → SCROLL-03
¿Galería con efecto zoom al scrollear?        → SCROLL-04
¿Escena con capas de profundidad?             → SCROLL-05
¿Slider premium con sonido + clip-path?       → SCROLL-06 (build custom)
```

---

## SCROLL-01 — Text Reveal by Word

**Archivo:** `text-reveal.tsx`
**Origen:** 21st.dev
**Técnica:** `useScroll` de Framer Motion mapea el `scrollYProgress` a la opacidad de cada palabra individualmente. El contenedor es `sticky` — el texto permanece visible mientras el usuario scrollea.

### Cuándo usarlo
- Manifiestos de marca ("Creemos que el diseño puede cambiar el mundo")
- Sección "misión" o "valores" con copy de impacto
- Cualquier párrafo que merece ser leído palabra por palabra
- Transiciones entre secciones donde el texto ancla la narrativa

### Cuándo NO usarlo
- Textos informativos o técnicos (el efecto no justifica la fricción de lectura)
- Móvil con scroll rápido (las palabras pasan sin leerse)
- Más de 30-40 palabras (el scroll se hace muy largo)

### Dependencias
```bash
npm install framer-motion
```

### Props

| Prop | Tipo | Descripción |
|------|------|-------------|
| `text` | string | El texto completo — se divide por espacios en palabras |
| `className` | string | Clases del contenedor exterior (h-[200vh] por defecto) |

### Cómo funciona el timing
El componente divide el scroll en `n` rangos iguales (uno por palabra). Cada palabra tiene `opacity: 0→1` en su rango. La velocidad de reveal depende de la longitud del texto y del `h-[200vh]` del contenedor — más alto = más tiempo por palabra.

```tsx
// Ajustar la altura del contenedor para controlar la velocidad:
<TextRevealByWord
  text="Tu manifiesto aquí..."
  className="h-[300vh]"  // más alto = reveal más lento
/>
```

### Personalizar tipografía
Los estilos del párrafo están hardcoded en el componente. Editar directamente:
```tsx
// En el componente, la clase del <p>:
"flex flex-wrap p-5 text-2xl font-bold text-black/20 dark:text-white/20 md:p-8 md:text-3xl lg:p-10 lg:text-4xl xl:text-5xl"

// Para un manifiesto grande:
"flex flex-wrap p-8 text-3xl font-black text-black/15 dark:text-white/15 md:text-5xl lg:text-6xl leading-tight tracking-tight"
```

### Color de las palabras reveladas
```tsx
// En el Word component, cambiar el color del texto activo:
<motion.span style={{ opacity }} className="text-black dark:text-white">

// Para color brand:
className="text-violet-600 dark:text-violet-400"
```

### Estructura de uso en página
```tsx
// El componente necesita espacio para scrollear — usarlo como sección standalone
<section>
  <TextRevealByWord
    text="Diseñamos experiencias que conectan marcas con personas. Cada pixel tiene intención. Cada animación tiene propósito."
    className="h-[250vh]"
  />
</section>
```

---

## SCROLL-02 — Container Scroll (3D Tilt)

**Archivo:** `container-scroll-animation.tsx`
**Origen:** 21st.dev (Aceternity UI)
**Técnica:** `useScroll` mapea el scroll a `rotateX` (20°→0°) y `scale` (1.05→1 desktop, 0.7→0.9 mobile). La "tarjeta" parece caer hacia adelante desde perspectiva 3D.

### Cuándo usarlo
- Product hero: mostrar una app/dashboard/screenshot que "cae" al hacer scroll
- SaaS landing: el producto se revela dramáticamente
- Cualquier imagen que merece una entrada cinematográfica
- Alternativa a video cuando se quiere mostrar UI del producto

### Cuándo NO usarlo
- Contenido sin imagen/screenshot central
- Páginas con mucho scroll previo (el efecto pierde el timing)
- Cuando el contenido dentro del Card necesita interacción

### Dependencias
```bash
npm install framer-motion
# Requiere next/image para el demo
```

### Props de ContainerScroll

| Prop | Tipo | Descripción |
|------|------|-------------|
| `titleComponent` | string \| ReactNode | Heading encima del card (se mueve hacia arriba con scroll) |
| `children` | ReactNode | Contenido dentro del card 3D (imagen, UI, video) |

### Personalizar el card
```tsx
// En el Card component, cambiar el estilo del contenedor:
className="max-w-5xl -mt-12 mx-auto h-[30rem] md:h-[40rem] w-full
  border-4 border-[#6C6C6C]     // borde gris oscuro
  bg-[#222222]                  // fondo negro
  rounded-[30px]"

// Para estilo light/premium:
border-4 border-zinc-200 bg-white rounded-[24px]

// Para estilo glassmorphism:
border border-white/20 bg-white/10 backdrop-blur-xl rounded-[24px]
```

### Uso típico con screenshot
```tsx
<ContainerScroll
  titleComponent={
    <div className="text-center">
      <p className="text-sm uppercase tracking-widest text-violet-500 mb-3">El producto</p>
      <h1 className="text-5xl md:text-7xl font-black">
        Tu dashboard,<br/>
        <span className="text-violet-500">reinventado</span>
      </h1>
    </div>
  }
>
  <img
    src="https://your-screenshot.png"
    alt="Dashboard preview"
    className="mx-auto rounded-2xl object-cover h-full w-full object-top"
    draggable={false}
  />
</ContainerScroll>
```

### Ajustar la intensidad del efecto
```tsx
// En el componente, cambiar los rangos de transformación:
const rotate = useTransform(scrollYProgress, [0, 1], [20, 0]);   // 20° = moderado
// Para efecto más dramático:
const rotate = useTransform(scrollYProgress, [0, 1], [35, 0]);
// Para efecto más sutil:
const rotate = useTransform(scrollYProgress, [0, 1], [10, 0]);
```

---

## SCROLL-03 — Scroll Expansion Hero

**Archivo:** `scroll-expansion-hero.tsx`
**Origen:** 21st.dev
**Técnica:** Wheel/touch events custom (NO usa ScrollTrigger) — intercepta el scroll para controlar `scrollProgress` (0→1) manualmente. La media se expande de 300px a ~1550px de ancho. El título se separa en dos palabras que se alejan horizontalmente. Soporte para video (incluyendo YouTube embed) e imagen.

### Cuándo usarlo
- Landing heroes de film, editorial, fotografía
- Portafolios creativos de alto impacto
- Cuando el video/imagen ES el hero y debe expandirse dramáticamente
- Proyectos donde la primera experiencia de scroll debe ser memorable

### Cuándo NO usarlo
- Páginas con mucho contenido que requiere scroll normal
- Cuando el usuario espera poder hacer scroll libremente desde el inicio
- Mobile con UX de scroll convencional (intercepta el scroll del sistema)
- Proyectos con navbar fixed que compite con el efecto

### Dependencias
```bash
npm install framer-motion next
# Requiere next/image
```

### Props

| Prop | Tipo | Default | Descripción |
|------|------|---------|-------------|
| `mediaType` | `'video' \| 'image'` | `'video'` | Tipo de media central |
| `mediaSrc` | string | — | URL del video o imagen |
| `posterSrc` | string | — | Poster del video (solo para video) |
| `bgImageSrc` | string | — | Imagen de fondo full-screen (desaparece al scrollear) |
| `title` | string | — | Título que se separa en dos palabras |
| `date` | string | — | Texto izquierdo bajo la media |
| `scrollToExpand` | string | — | Texto derecho bajo la media ("Scroll to expand") |
| `textBlend` | boolean | `false` | Activa `mix-blend-difference` en el título |
| `children` | ReactNode | — | Contenido que aparece después de la expansión |

### Cómo funciona el título
El `title` se divide en primera palabra y resto:
```tsx
// title="Immersive Video"
firstWord = "Immersive"   // se mueve a la izquierda
restOfTitle = "Video"     // se mueve a la derecha
```
Para títulos de 3+ palabras, solo la primera va a la izquierda y el resto a la derecha. Para efecto máximo: **títulos de 2 palabras**.

### Variantes de uso

**Con video:**
```tsx
<ScrollExpandMedia
  mediaType="video"
  mediaSrc="https://tu-video.mp4"
  posterSrc="https://poster.jpg"
  bgImageSrc="https://fondo.jpg"
  title="Diseño Digital"
  date="2025"
  scrollToExpand="Scroll para explorar"
  textBlend
>
  {/* Contenido después de la expansión */}
</ScrollExpandMedia>
```

**Con YouTube:**
```tsx
mediaSrc="https://www.youtube.com/watch?v=VIDEO_ID"
// El componente convierte automáticamente a embed con autoplay + mute
```

**Con imagen:**
```tsx
<ScrollExpandMedia
  mediaType="image"
  mediaSrc="https://imagen-hero.jpg"
  bgImageSrc="https://fondo.jpg"
  title="Portfolio Visual"
  scrollToExpand="Scroll"
/>
```

### Importante: scroll interceptado
El componente **toma control del scroll** hasta que la media esté 100% expandida. El usuario no puede scrollear el resto de la página hasta que complete el gesto de expansión. Planificar el UX en consecuencia.

---

## SCROLL-04 — Zoom Parallax

**Archivo:** `zoom-parallax.tsx`
**Origen:** 21st.dev
**Técnica:** Framer Motion `useScroll` + `useTransform` asigna diferentes valores de `scale` (4x a 9x) a cada imagen. El contenedor es `sticky` — mientras el usuario scrollea, cada capa escala a diferente velocidad creando profundidad.

### Cuándo usarlo
- Galerías de portfolios creativos (fotografía, arte, diseño)
- Secciones de "trabajos" o "proyectos" con imagen fuerte
- Transición entre hero y contenido principal
- Cuando se tienen 5-7 imágenes de alta calidad del mismo proyecto

### Cuándo NO usarlo
- Menos de 4 imágenes (el efecto necesita capas para funcionar)
- Imágenes de baja resolución (el zoom las pixelará)
- Proyectos con mobile como plataforma principal (el layout está pensado para desktop)

### Dependencias
```bash
npm install framer-motion
# El demo usa @studio-freight/lenis pero el componente en sí no lo requiere
npm install @studio-freight/lenis  # opcional, para scroll suave
```

### Props

| Prop | Tipo | Descripción |
|------|------|-------------|
| `images` | `{src: string, alt?: string}[]` | Array de imágenes (máximo 7). Las primeras 7 tienen posicionamiento definido. |

### Escala por posición
Cada imagen tiene una escala de zoom diferente al scrollear:
```
images[0] → scale 1→4  (más lento, fondo)
images[1] → scale 1→5
images[2] → scale 1→6
images[3] → scale 1→5
images[4] → scale 1→6
images[5] → scale 1→8
images[6] → scale 1→9  (más rápido, primer plano)
```

### Posicionamiento de cada imagen
El componente tiene posiciones hardcoded para cada índice:
```
images[0] → centro, tamaño base 25vh x 25vw
images[1] → arriba izquierda (-30vh, 5vw), 30vh x 35vw
images[2] → arriba derecha (-10vh, -25vw), 45vh x 20vw
images[3] → centro derecha (0, 27.5vw), 25vh x 25vw
images[4] → abajo izquierda (27.5vh, 5vw), 25vh x 20vw
images[5] → abajo izquierda (27.5vh, -22.5vw), 25vh x 30vw
images[6] → abajo derecha (22.5vh, 25vw), 15vh x 15vw
```

### Implementación con Lenis (scroll suave)
```tsx
useEffect(() => {
  const lenis = new Lenis();
  function raf(time: number) {
    lenis.raf(time);
    requestAnimationFrame(raf);
  }
  requestAnimationFrame(raf);
}, []);
```

### Estructura de página recomendada
```tsx
<main>
  {/* Sección intro antes del efecto */}
  <div className="h-[50vh] flex items-center justify-center">
    <h1>Nuestro trabajo</h1>
  </div>

  {/* El efecto — ocupa 300vh internamente */}
  <ZoomParallax images={portfolioImages} />

  {/* Contenido después */}
  <div className="h-[50vh]" />
</main>
```

---

## SCROLL-05 — Multi-Layer Parallax (GSAP)

**Archivo:** `parallax-scrolling.tsx`
**Origen:** 21st.dev
**Técnica:** GSAP `ScrollTrigger` con `scrub:0` anima 4 capas de imagen a diferentes velocidades `yPercent`. Lenis suaviza el scroll nativo. El resultado es una escena con profundidad cinemática real.

### Cuándo usarlo
- Escenas con capas naturales: montañas, bosque, ciudad, océano
- Secciones hero con imagen dividida en planos
- Proyectos donde el storytelling visual es el diferenciador
- Agencias creativas, portfolios de fotografía, marcas de naturaleza/outdoor

### Cuándo NO usarlo
- Imágenes que no tienen separación natural de planos (foto de producto plana)
- Proyectos sin las 4 imágenes de capa necesarias
- Mobile como prioridad (GSAP ScrollTrigger tiene overhead en mobile)
- Cuando el tiempo de desarrollo es limitado (requiere preparar las imágenes)

### Dependencias
```bash
npm install gsap @studio-freight/lenis
```

### Cómo funciona el sistema de capas
El componente espera 4 elementos con `data-parallax-layer="1"` a `"4"`:
```
Layer 1 → yPercent: 70  (fondo lejano, se mueve más)
Layer 2 → yPercent: 55
Layer 3 → yPercent: 40  (texto del título)
Layer 4 → yPercent: 10  (primer plano, se mueve menos)
```

### Preparar las imágenes
Para el efecto funcione visualmente, las imágenes deben ser **capas separadas de una misma escena**. Opciones:
1. **Fotografía con profundidad** — cielo, montañas lejanas, árboles medios, primer plano
2. **Ilustración por capas** — exportar cada plano como PNG transparente
3. **Recorte manual** — usar Photoshop/Figma para separar planos de una foto

### CSS requerido
El componente usa clases custom. Agregar a `globals.css`:
```css
.parallax {
  overflow: hidden;
}

.parallax__header {
  position: relative;
  height: 100vh;
  overflow: hidden;
}

.parallax__visuals {
  position: absolute;
  inset: 0;
  overflow: hidden;
}

.parallax__black-line-overflow {
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  height: 2px;
  background: black;
  z-index: 10;
}

.parallax__layers {
  position: relative;
  height: 200vh; /* ScrollTrigger necesita espacio */
}

.parallax__layer-img {
  position: absolute;
  width: 100%;
  height: 100vh;
  object-fit: cover;
  object-position: center;
}

.parallax__layer-title {
  position: absolute;
  width: 100%;
  height: 100vh;
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 5;
}

.parallax__title {
  font-size: clamp(4rem, 12vw, 10rem);
  font-weight: 900;
  color: white;
  text-shadow: 0 2px 40px rgba(0,0,0,0.3);
  letter-spacing: -0.02em;
}

.parallax__fade {
  position: absolute;
  bottom: 0;
  left: 0;
  right: 0;
  height: 30%;
  background: linear-gradient(to bottom, transparent, black);
}

.parallax__content {
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 4rem;
  background: black;
  min-height: 40vh;
}
```

### Ajustar la velocidad de cada capa
```tsx
const layers = [
  { layer: "1", yPercent: 70 },   // más movimiento = más lejano
  { layer: "2", yPercent: 55 },
  { layer: "3", yPercent: 40 },   // texto
  { layer: "4", yPercent: 10 },   // menos movimiento = más cercano
];
// Para efecto más dramático: aumentar los yPercent
// Para efecto más sutil: reducirlos (ej: 40, 30, 20, 5)
```

---

## SCROLL-06 — FX Slider Premium (Build Spec)

**Archivo:** A construir — `fx-slider.tsx`
**Origen:** Framer component (referencia: `framer.com/m/fx-Slider-GVGv.js`)
**Técnica a implementar:** Clip-path animations + sonido + layout 3 columnas sincronizado + GSAP/Framer Motion

### Por qué construirlo custom
El componente original es un Framer component cerrado. Construirlo custom permite:
- Integración directa con Next.js/React sin wrapper de Framer
- Control total sobre el diseño y las transiciones
- Sin dependencia del runtime de Framer

### Spec de construcción

**Layout:**
```
[columna izquierda] [imagen central] [columna derecha]
      texto              clip-path           texto
   sincronizado         transition         sincronizado
```

**Efectos a implementar:**
- `clip-path` reveal en transición entre slides (ej: `inset(0 100% 0 0)` → `inset(0 0% 0 0)`)
- Parallax dentro de la imagen (la imagen se mueve más rápido que el contenedor)
- Sonido en hover, click y transición (Web Audio API o archivos `.mp3` ligeros)
- Progress bar con contador de slides (`01 / 05`)
- Auto-advance con pausa en hover

**Stack recomendado:**
```bash
npm install framer-motion gsap
# Sonido: usar archivos .mp3 en /public/sounds/ + new Audio()
```

**Estructura de datos:**
```tsx
type FXSlide = {
  id: number;
  title: string;
  subtitle: string;
  description: string;
  imageSrc: string;
  leftColumn: { label: string; value: string }[];
  rightColumn: { label: string; value: string }[];
  soundHover?: string;  // URL al .mp3
  soundClick?: string;
};
```

**Animación de transición principal:**
```tsx
// Al cambiar slide:
// 1. clip-path de la imagen: inset(0 100% 0 0) → inset(0 0% 0 0) en 0.8s ease
// 2. Las columnas de texto hacen fade + translateY simultáneamente
// 3. El progress bar avanza con spring animation
// 4. Se dispara soundClick.play()

const transition = {
  clipPath: ["inset(0 100% 0 0)", "inset(0 0% 0 0)"],
  transition: { duration: 0.8, ease: [0.76, 0, 0.24, 1] }
};
```

**Sonido (implementación mínima):**
```tsx
const playSound = (src: string) => {
  const audio = new Audio(src);
  audio.volume = 0.3;
  audio.play().catch(() => {}); // silenciar error si autoplay bloqueado
};
```

### Cuándo construirlo
- Proyecto de alto presupuesto donde la experiencia es el diferenciador
- Portfolio de agencia o fotógrafo
- Presentación de producto premium (moda, arquitectura, lujo)
- Cuando ningún SCROLL-01 a SCROLL-05 cubre el caso de uso

---

## SCROLL-07 — Unfocused+ Directional Blur Reveal (Build Spec)

**Archivo:** A construir — `unfocused-media.tsx`
**Origen:** Framer component (Unfocused+)
**Técnica a implementar:** Blur direccional animado (CSS filter + canvas/SVG) con scroll-based reveal y control de ángulo + falloff

### Qué hace
Una imagen o video comienza completamente borrosa con blur direccional (como motion blur fotográfico) y se va revelando nítida al scrollear o al triggerear una animación. El blur tiene ángulo ajustable (45° por defecto) y falloff (gradiente de intensidad).

### Props del panel Framer (referencia para construir)
```
Media:      Image | Video
Fit:        Cover / Contain / Fill
Blur:       0–200  (intensidad del blur, default 200)
Angle:      0–360° (dirección del blur, default 45°)
Falloff:    0–1    (gradiente del blur: 0=uniforme, 1=máximo falloff)
Transition: Ease In Out (curva de animación)
Animation:  scroll-based | variant-triggered
```

### Spec de construcción

**Técnica recomendada — SVG feGaussianBlur con feBlend:**
```tsx
// El blur direccional se puede lograr con un SVG filter custom
// que aplica blur solo en un eje rotado por el ángulo

const DirectionalBlur = ({ blur, angle, falloff, progress }) => {
  const stdX = blur * Math.cos(angle * Math.PI / 180) * (1 - progress);
  const stdY = blur * Math.sin(angle * Math.PI / 180) * (1 - progress);

  return (
    <>
      <svg width="0" height="0" className="absolute">
        <defs>
          <filter id="directional-blur">
            <feGaussianBlur stdDeviation={`${stdX} ${stdY}`} />
          </filter>
        </defs>
      </svg>
      <div style={{ filter: "url(#directional-blur)" }}>
        {children}
      </div>
    </>
  );
};
```

**Implementación con Framer Motion + scroll:**
```tsx
import { motion, useScroll, useTransform } from "framer-motion";

export function UnfocusedMedia({
  src,
  type = "image",
  blur = 20,         // en px (200 de Framer ≈ 20px CSS)
  angle = 45,        // grados
  falloff = 1,
  scrollBased = true,
}: UnfocusedMediaProps) {
  const ref = useRef(null);
  const { scrollYProgress } = useScroll({ target: ref, offset: ["start end", "center center"] });

  // Mapear scroll a blur: empieza borroso, termina nítido
  const blurValue = useTransform(scrollYProgress, [0, 1], [blur, 0]);

  // Calcular stdDeviation por eje según el ángulo
  const rad = (angle * Math.PI) / 180;
  const stdX = useTransform(blurValue, v => Math.abs(v * Math.cos(rad)));
  const stdY = useTransform(blurValue, v => Math.abs(v * Math.sin(rad)));

  return (
    <div ref={ref} className="relative overflow-hidden">
      <MotionSvgFilter stdX={stdX} stdY={stdY} />
      <motion.div style={{ filter: "url(#dir-blur)" }}>
        {type === "image"
          ? <img src={src} className="w-full h-full object-cover" />
          : <video src={src} autoPlay muted loop playsInline className="w-full h-full object-cover" />
        }
      </motion.div>
    </div>
  );
}
```

### Casos de uso
- Revelar hero images al hacer scroll (llegan borrosas y se enfocan)
- Transiciones entre secciones donde el fondo se desenfoca
- Efectos de "profundidad de campo" en portfolios de fotografía
- Cualquier imagen que merece una entrada dramática y cinematográfica

### Cuándo construirlo
- Portfolios de fotografía/cine donde el blur tiene significado estético
- Landing pages de producto con hero image de alto impacto
- Cuando HERO-01 (foto full-screen) necesita más drama en la entrada
