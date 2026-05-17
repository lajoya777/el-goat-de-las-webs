# Cohesión de Secciones — Sistema de Backgrounds y Unidad Visual

## El Problema que este archivo resuelve

Un sitio web se ve "barato" cuando sus secciones parecen diseñadas por personas distintas en días distintos. Se ve "premium" cuando cada sección es claramente parte del mismo universo visual — como capítulos del mismo libro, no como páginas de revistas distintas.

La cohesión no viene de hacer todo igual. Viene de un **sistema compartido**: mismos motivos, misma temperatura de color, misma lógica de espaciado, misma filosofía de movimiento.

---

## ADN de una Sección — Las 3 Capas Obligatorias

Cada sección tiene exactamente 3 capas. Siempre. Sin excepción.

```
┌─────────────────────────────────────┐
│  CAPA 3: Contenido                  │  z-20 — texto, cards, CTAs, media
│  CAPA 2: Elementos Decorativos      │  z-10 — formas, gradientes, partículas
│  CAPA 1: Background base            │  z-0  — color sólido, gradiente base, imagen
└─────────────────────────────────────┘
```

**Capa 1 — Background Base:**
Define el "mood" de la sección. Nunca vacía — incluso un `bg-black` o `bg-white` es una decisión activa.

**Capa 2 — Elementos Decorativos:**
Los elementos que "hacen que se vea premium" sin ser contenido funcional. Gradientes radiales, meshes, blobs, líneas geométricas, texturas sutiles. SIEMPRE `pointer-events-none` y `select-none`.

**Capa 3 — Contenido:**
Lo que el usuario lee, ve y con lo que interactúa. Siempre con contraste garantizado contra las capas inferiores.

### Implementación tipo:
```tsx
<section className="relative overflow-hidden bg-[#0A0A0A] py-24 md:py-32">
  {/* CAPA 2: Decorativa */}
  <div className="pointer-events-none select-none absolute inset-0 z-10">
    <div className="absolute top-0 left-1/4 w-96 h-96 bg-violet-500/10 rounded-full blur-3xl" />
    <div className="absolute bottom-0 right-1/4 w-72 h-72 bg-blue-500/8 rounded-full blur-3xl" />
  </div>

  {/* CAPA 3: Contenido */}
  <div className="relative z-20 max-w-7xl mx-auto px-6 lg:px-8">
    {/* contenido */}
  </div>
</section>
```

---

## Sistema de Paleta de Secciones — Cómo alternar sin perder cohesión

### El error más común: backgrounds aleatorios
```
Sección 1: bg-white
Sección 2: bg-gray-900
Sección 3: bg-white
Sección 4: bg-slate-800
Sección 5: bg-gray-50
```
Esto no es "variedad" — es inconsistencia. El ojo lo lee como caos.

### El sistema correcto: Definir 3 valores de background y no salirsede ellos

```
BG-PRIMARY:   El tono base (el más usado, el "neutro" del sitio)
BG-SECONDARY: Una variación sutil del primario (más claro o más oscuro)
BG-ACCENT:    El "moment" — una sección que usa color de brand como fondo
```

**Para sitios oscuros (dark theme):**
```
BG-PRIMARY:   bg-[#080808] o bg-zinc-950
BG-SECONDARY: bg-[#111111] o bg-zinc-900
BG-ACCENT:    bg-gradient-to-br from-violet-950 to-indigo-950
```

**Para sitios claros (light theme):**
```
BG-PRIMARY:   bg-white
BG-SECONDARY: bg-gray-50 o bg-slate-50
BG-ACCENT:    bg-gradient-to-br from-brand-50 to-brand-100
```

**Patrón de alternancia:**
```
Hero:        BG-ACCENT (impacto máximo al entrar)
Sección 2:   BG-PRIMARY
Sección 3:   BG-SECONDARY (contraste sutil)
Sección 4:   BG-PRIMARY
Sección 5:   BG-ACCENT (reactivar impacto visual antes del CTA)
Footer:      BG-SECONDARY o más oscuro
```

Nunca dos BG-ACCENT consecutivos. El acento funciona por contraste.

---

## Transiciones entre Secciones — Prohibido el corte abrupto

### Método 1: Gradiente de transición (el más usado)
La sección anterior termina fundiéndose con el fondo de la siguiente:
```tsx
{/* Final de sección anterior */}
<div className="absolute bottom-0 left-0 right-0 h-32
  bg-gradient-to-b from-transparent to-[#080808]" />

{/* La siguiente sección tiene bg-[#080808] — se funde perfectamente */}
```

### Método 2: Forma geométrica de transición
Un SVG o div con clip-path que crea una transición diagonal, curva o en onda:
```tsx
<div className="absolute -bottom-1 left-0 right-0 overflow-hidden">
  <svg viewBox="0 0 1440 80" className="w-full fill-[#111111]">
    <path d="M0,40 C360,80 1080,0 1440,40 L1440,80 L0,80 Z" />
  </svg>
</div>
```
El `fill` debe ser el background de la SIGUIENTE sección.

### Método 3: Overlap de elemento (el más premium)
Un elemento de la sección siguiente "sube" visualmente sobre la sección anterior:
```tsx
{/* Sección anterior termina aquí */}
<section className="pb-32"> {/* pb generoso para dar espacio al overlap */}
  ...
</section>

{/* Sección siguiente empieza con elemento que sube */}
<section className="relative -mt-16">
  <div className="relative z-10 max-w-4xl mx-auto">
    <div className="bg-white rounded-2xl shadow-2xl p-8 md:p-12">
      {/* Este card "flota" sobre la sección anterior */}
    </div>
  </div>
</section>
```

### Método 4: Línea decorativa animada
Una línea, gradiente horizontal, o elemento visual que actúa como transición consciente:
```tsx
<div className="relative py-4">
  <div className="absolute inset-0 flex items-center">
    <div className="w-full border-t border-white/10" />
  </div>
  <div className="relative flex justify-center">
    <span className="bg-[#080808] px-4">
      <div className="w-1 h-1 rounded-full bg-violet-400" />
    </span>
  </div>
</div>
```

---

## Motivos Visuales Recurrentes — Cómo crear unidad

Un sitio premium tiene 2-3 motivos visuales que se repiten a lo largo del scroll. El usuario los "reconoce" inconscientemente y eso genera sensación de coherencia.

### Ejemplos de motivos recurrentes:

**Motivo tipográfico:** Un número grande en gris claro/oscuro en el fondo de varias secciones
```tsx
<span className="absolute top-8 right-8 text-[200px] font-black text-white/3
  select-none pointer-events-none leading-none">
  01
</span>
```

**Motivo geométrico:** Un círculo con borde (ring) que aparece en distintas secciones
```tsx
<div className="absolute -right-32 top-1/2 w-[600px] h-[600px]
  rounded-full border border-white/5 pointer-events-none" />
```

**Motivo de luz:** Blob de gradiente radial en colores del brand, siempre en las mismas posiciones relativas (arriba-izquierda o abajo-derecha):
```tsx
// Siempre arriba-derecha en secciones impares
<div className="absolute -top-40 -right-40 w-96 h-96
  bg-violet-500/15 rounded-full blur-3xl pointer-events-none" />
// Siempre abajo-izquierda en secciones pares
<div className="absolute -bottom-40 -left-40 w-96 h-96
  bg-blue-500/10 rounded-full blur-3xl pointer-events-none" />
```

### Regla de los motivos:
- **Mínimo 2** motivos que se repiten a lo largo del sitio
- **Máximo 3** — más de 3 se vuelve ruido
- Cada motivo tiene su posición relativa estándar (no varía arbitrariamente)
- La intensidad (opacity) puede variar por sección — más visible en secciones BG-ACCENT

---

## Temperatura de Color — La regla invisible

Todos los colores del sitio deben tener la **misma temperatura base**.

**Temperatura fría** (blues, purples, teals): tecnología, fintech, SaaS, lujo moderno
**Temperatura cálida** (ambers, oranges, reds): alimentos, lifestyle, energía, creatividad
**Temperatura neutra** (grays, blacks, whites): moda, arquitectura, consultoría premium

**Regla crítica:** Si el brand color es frío (ej. #6366F1 — indigo), TODOS los decorativos son fríos:
```
✅ Gradiente decorativo: violet/purple/blue
✅ Glow de botón: indigo/violet
❌ Gradiente decorativo: orange/amber (temperatura opuesta — se ve accidental)
```

Si mezclas temperaturas, debe ser intencional y en proporción 80/20 (temperatura dominante / acento opuesto para tensión visual).

---

## El Sistema de "Profundidad Visible" — Layering Premium

Los sitios premium tienen sensación de profundidad — como si hubiera capas entre el fondo y el contenido. Se logra con:

### Blur progresivo de fondos:
```
Más difuso (blur-3xl) = más atrás
Menos difuso (blur-xl) = más adelante
Sin blur = primer plano
```

### Opacidades decrecientes hacia el fondo:
```
Elemento de contenido: opacity-100
Elemento decorativo cercano: opacity/20 a opacity/30
Elemento decorativo lejano: opacity/5 a opacity/10
Background texture: opacity/3 a opacity/5
```

### Grid o dot pattern sutilísimo como textura de fondo:
```tsx
// Dot grid — add to bg layer
<div className="absolute inset-0 bg-[radial-gradient(circle,_rgba(255,255,255,0.05)_1px,_transparent_1px)]
  bg-[size:32px_32px] pointer-events-none" />
```
```tsx
// Grid lines
<div className="absolute inset-0 bg-[linear-gradient(rgba(255,255,255,0.03)_1px,transparent_1px),
  linear-gradient(90deg,rgba(255,255,255,0.03)_1px,transparent_1px)]
  bg-[size:64px_64px] pointer-events-none" />
```
Siempre máximo `opacity-50` en el patrón. Si se ve mucho, se redujo a `opacity-30`.

---

## Ritmo Horizontal — El Alineamiento que une todo

Uno de los signos más claros de profesionalismo: todos los elementos del sitio comparten el mismo eje de alineación horizontal.

**Regla:** El contenido de todas las secciones debe estar contenido en el mismo `max-w-7xl mx-auto px-6 lg:px-8`. Sin excepción. Las secciones full-bleed (imagen de fondo, video) son la única excepción — pero su contenido TEXTUAL sigue dentro del container estándar.

**Variaciones permitidas:**
- Texto centrado en algunas secciones, izquierda en otras: OK
- Contenido en `max-w-3xl` para secciones de texto largo: OK (dentro del container estándar)
- Un elemento visual que "rompe" la grilla intencionalmente: OK si el padre tiene `overflow-hidden`

**Variaciones prohibidas:**
- Cambiar el container de `max-w-7xl` a `max-w-6xl` a la mitad del sitio
- Padding diferente (`px-4` en una sección, `px-8` en otra) sin razón
- Secciones que tienen el texto alineado a un lado diferente sin narrativa que lo justifique

---

## Scroll Unificado — La Experiencia de Continuidad

El usuario no debe sentir que "llegó a una nueva página" al hacer scroll. Debe sentir que está avanzando en una misma experiencia.

### Técnica 1: Velocidades de parallax consistentes
Si una sección usa parallax al 50% del scroll speed, las demás secciones también. No mezclar 20% con 80% sin razón.

### Técnica 2: Easing curves idénticas
Todo el sitio usa el mismo set de curves. Definir en GSAP defaults:
```js
gsap.defaults({
  ease: "power2.out",  // Para entradas
  duration: 0.8,
});
// Para scroll: scrub: 1.5 consistente en todo el sitio
```
Nunca mezclar `power2.out` con `back.out` y `elastic.out` en el mismo sitio sin sistema.

### Técnica 3: Velocidad de reveal coherente
Si los headlines tienen reveal en 0.8s, todos los headlines del sitio son 0.8s. Si las cards tienen stagger de 0.1s, es 0.1s en todo el sitio. El usuario "aprende" el ritmo del sitio inconscientemente.

### Técnica 4: El hilo narrativo visual
Hay UN elemento visual que atraviesa todo el scroll — puede ser:
- Una línea vertical que "crece" con el scroll
- Un círculo de progress en la esquina
- Un color de acento que reaparece estratégicamente
- Una tipografía gigante de fondo que cambia de sección a sección

Este elemento une todas las secciones como capítulos del mismo libro.

---

## Checklist de Cohesión antes de entregar

```
BACKGROUNDS:
□ Máximo 3 valores de background en todo el sitio
□ No hay dos secciones BG-ACCENT consecutivas
□ Todas las transiciones entre secciones usan uno de los 4 métodos
□ Los backgrounds siguen temperatura de color consistente

CAPAS:
□ Cada sección tiene las 3 capas (background, decorativa, contenido)
□ Elementos decorativos son pointer-events-none y select-none
□ El contenido siempre tiene contraste garantizado con las capas inferiores

MOTIVOS:
□ Hay 2-3 motivos visuales recurrentes identificados y usados consistentemente
□ Los blobs/gradientes decorativos siguen posiciones relativas estándar
□ Las opacidades de los decorativos siguen la escala de profundidad

RITMO:
□ Todos los containers usan el mismo max-width y padding
□ Las curvas de animación son las mismas en todo el sitio
□ Los tiempos de reveal son consistentes para el mismo tipo de elemento
□ Hay un "hilo" visual que atraviesa el scroll completo
```
