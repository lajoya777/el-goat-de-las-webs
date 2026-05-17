# Animaciones Cinematográficas — Los Patrones de los Sitios de $10,000+

## Mentalidad Fundamental

Un sitio web de $10k+ no tiene "animaciones". Tiene una **experiencia orquestada** donde cada movimiento tiene un propósito narrativo. La diferencia entre hover effects básicos y animaciones cinematográficas no es complejidad técnica — es **intención dramática**.

Pregunta clave antes de cada animación: **¿Qué historia está contando este movimiento?**

- Un texto que se revela letra a letra dice: "esto merece ser leído con atención"
- Un elemento que sigue al cursor dice: "este sitio responde a ti, es vivo"
- Una sección que se desbloquea con el scroll dice: "te estoy guiando en un viaje"
- Un fondo que respira dice: "hay vida aquí, no es una página estática"

Sin esta intención → decoración. Con ella → experiencia inmersiva.

---

## Los 12 Patrones Cinematográficos Obligatorios

### PATRÓN 1 — Kinetic Typography: El Texto como Evento

El texto no "aparece". Se manifiesta. Esta es la diferencia más visible entre un sitio genérico y uno premium.

#### Técnica A — Clip-Path Reveal (el más impactante)
El texto emerge desde abajo como si rompiera una barrera invisible:
```tsx
// Cada línea del headline se envuelve en un overflow-hidden
// y el texto sube desde fuera del clip

// HTML structure:
<div className="overflow-hidden">
  <h1 className="hero-line-1 translate-y-full opacity-0">
    Transformamos
  </h1>
</div>
<div className="overflow-hidden">
  <h1 className="hero-line-2 translate-y-full opacity-0">
    negocios digitales
  </h1>
</div>

// GSAP animation:
gsap.timeline({ delay: 0.3 })
  .to(".hero-line-1", {
    y: 0,
    opacity: 1,
    duration: 1.0,
    ease: "power4.out",
  })
  .to(".hero-line-2", {
    y: 0,
    opacity: 1,
    duration: 1.0,
    ease: "power4.out",
  }, "-=0.7"); // overlap de 0.7s → fluidez cinematográfica
```

#### Técnica B — Word-by-Word con Blur (el más elegante)
Cada palabra aparece con un micro-desenfoque que se disipa:
```tsx
// Separar el título en spans por palabra antes de animar
const words = "Diseñamos la experiencia que tus usuarios no olvidan".split(" ");

// En el JSX:
<h1 className="flex flex-wrap gap-x-3">
  {words.map((word, i) => (
    <span key={i} className={`hero-word word-${i} opacity-0 blur-sm`}>
      {word}
    </span>
  ))}
</h1>

// GSAP:
gsap.to(".hero-word", {
  opacity: 1,
  filter: "blur(0px)",
  duration: 0.6,
  stagger: 0.06, // 60ms entre cada palabra
  ease: "power2.out",
  delay: 0.5,
});
```

#### Técnica C — Scramble de caracteres (el más tecnológico)
Los caracteres se "descifran" para revelar el texto final. Sin plugins externos:
```tsx
function TextScramble({ text, delay = 0 }: { text: string; delay?: number }) {
  const [displayText, setDisplayText] = useState(text);
  const chars = "!<>-_\\/[]{}—=+*^?#@$%&";

  useEffect(() => {
    const timeout = setTimeout(() => {
      let iteration = 0;
      const interval = setInterval(() => {
        setDisplayText(
          text.split("").map((char, index) => {
            if (index < iteration) return text[index];
            if (char === " ") return " ";
            return chars[Math.floor(Math.random() * chars.length)];
          }).join("")
        );
        if (iteration >= text.length) clearInterval(interval);
        iteration += 1/3; // velocidad del descifrado
      }, 30);
    }, delay * 1000);
    return () => clearTimeout(timeout);
  }, [text]);

  return <span className="font-mono">{displayText}</span>;
}
```

#### Técnica D — Counter animado (para números de impacto)
```tsx
function AnimatedCounter({ end, duration = 2, suffix = "" }) {
  const countRef = useRef(null);

  useEffect(() => {
    const observer = new IntersectionObserver(([entry]) => {
      if (entry.isIntersecting) {
        gsap.fromTo(
          { value: 0 },
          { value: end, duration, ease: "power2.out",
            onUpdate: function() {
              if (countRef.current) {
                countRef.current.textContent =
                  Math.round(this.targets()[0].value).toLocaleString() + suffix;
              }
            }
          }
        );
        observer.disconnect();
      }
    }, { threshold: 0.5 });

    if (countRef.current) observer.observe(countRef.current);
    return () => observer.disconnect();
  }, [end]);

  return <span ref={countRef}>0{suffix}</span>;
}

// Uso:
<AnimatedCounter end={2847} suffix="+" /> // → "2,847+"
<AnimatedCounter end={99} suffix="%" />   // → "99%"
```

---

### PATRÓN 2 — Pinned Storytelling: Una Pantalla, Múltiples Historias

La técnica más impactante de scroll storytelling: la sección se "congela" mientras el contenido dentro evoluciona.

```tsx
// Estructura HTML:
<section ref={sectionRef} className="relative h-[400vh]"> {/* 4x la altura del viewport */}
  <div className="sticky top-0 h-screen flex items-center overflow-hidden">
    {/* Lado izquierdo: texto que cambia */}
    <div className="w-1/2 px-16">
      <div className="step step-1">
        <p className="eyebrow">Paso 1</p>
        <h3>Analizamos tu negocio</h3>
        <p>Entendemos cada proceso...</p>
      </div>
      <div className="step step-2 opacity-0">
        <p className="eyebrow">Paso 2</p>
        <h3>Diseñamos la solución</h3>
        <p>Creamos un sistema a medida...</p>
      </div>
      <div className="step step-3 opacity-0">
        <p className="eyebrow">Paso 3</p>
        <h3>Implementamos juntos</h3>
        <p>Lanzamos y optimizamos...</p>
      </div>
    </div>

    {/* Lado derecho: visual que cambia */}
    <div className="w-1/2 relative h-full">
      <div className="visual-1 absolute inset-0">
        {/* Imagen/animación paso 1 */}
      </div>
      <div className="visual-2 absolute inset-0 opacity-0">
        {/* Imagen/animación paso 2 */}
      </div>
    </div>
  </div>
</section>

// GSAP ScrollTrigger:
useLayoutEffect(() => {
  const ctx = gsap.context(() => {
    const tl = gsap.timeline({
      scrollTrigger: {
        trigger: sectionRef.current,
        start: "top top",
        end: "bottom bottom",
        scrub: 1,
      }
    });

    // Transición de paso 1 → paso 2
    tl.to(".step-1", { opacity: 0, y: -30, duration: 0.3 })
      .fromTo(".step-2", { opacity: 0, y: 30 }, { opacity: 1, y: 0, duration: 0.3 }, "<0.1")
      .fromTo(".visual-2", { opacity: 0 }, { opacity: 1, duration: 0.3 }, "<")
    // Transición de paso 2 → paso 3
      .to(".step-2", { opacity: 0, y: -30, duration: 0.3 })
      .fromTo(".step-3", { opacity: 0, y: 30 }, { opacity: 1, y: 0, duration: 0.3 }, "<0.1");
  }, sectionRef);

  return () => ctx.revert();
}, []);
```

---

### PATRÓN 3 — Multi-Layer Parallax: Profundidad Real

Tres o más capas moviéndose a diferentes velocidades crea una ilusión de profundidad tridimensional.

```tsx
useLayoutEffect(() => {
  const ctx = gsap.context(() => {
    // Capa 1: Fondo (más lento — sensación de lejanía)
    gsap.to(".parallax-bg", {
      yPercent: -15,
      ease: "none",
      scrollTrigger: {
        trigger: ".parallax-section",
        start: "top bottom",
        end: "bottom top",
        scrub: true,
      }
    });

    // Capa 2: Elementos medios (velocidad media)
    gsap.to(".parallax-mid", {
      yPercent: -30,
      ease: "none",
      scrollTrigger: {
        trigger: ".parallax-section",
        start: "top bottom",
        end: "bottom top",
        scrub: true,
      }
    });

    // Capa 3: Elementos foreground (más rápido — sensación de cercanía)
    gsap.to(".parallax-fg", {
      yPercent: -50,
      ease: "none",
      scrollTrigger: {
        trigger: ".parallax-section",
        start: "top bottom",
        end: "bottom top",
        scrub: true,
      }
    });

    // Bonus: título que se mueve en dirección opuesta (efecto zoom-out)
    gsap.to(".parallax-title", {
      scale: 1.1,
      yPercent: 20,
      ease: "none",
      scrollTrigger: {
        trigger: ".parallax-section",
        start: "top bottom",
        end: "bottom top",
        scrub: true,
      }
    });
  });

  return () => ctx.revert();
}, []);
```

---

### PATRÓN 4 — Magnetic Buttons: El Elemento que Responde a Ti

Los botones premium se "mueven hacia" el cursor cuando está cerca. Hace que el sitio se sienta vivo.

```tsx
function MagneticButton({ children, className, strength = 30 }) {
  const buttonRef = useRef(null);
  const [position, setPosition] = useState({ x: 0, y: 0 });

  const handleMouseMove = (e: React.MouseEvent) => {
    const rect = buttonRef.current?.getBoundingClientRect();
    if (!rect) return;

    const centerX = rect.left + rect.width / 2;
    const centerY = rect.top + rect.height / 2;
    const distX = (e.clientX - centerX) / rect.width;
    const distY = (e.clientY - centerY) / rect.height;

    setPosition({ x: distX * strength, y: distY * strength });
  };

  const handleMouseLeave = () => {
    // Spring back to original position
    setPosition({ x: 0, y: 0 });
  };

  return (
    <motion.button
      ref={buttonRef}
      className={className}
      onMouseMove={handleMouseMove}
      onMouseLeave={handleMouseLeave}
      animate={{ x: position.x, y: position.y }}
      transition={{ type: "spring", stiffness: 150, damping: 15 }}
    >
      {children}
    </motion.button>
  );
}

// Uso:
<MagneticButton
  className="px-8 py-4 bg-violet-600 text-white rounded-full font-semibold"
  strength={25}
>
  Comenzar ahora
</MagneticButton>
```

---

### PATRÓN 5 — Custom Cursor: La Identidad del Sitio se Mueve con el Usuario

Un cursor personalizado es uno de los elementos más definitorios de un sitio premium.

```tsx
function CustomCursor() {
  const cursorRef = useRef(null);
  const dotRef = useRef(null);
  const [isHovering, setIsHovering] = useState(false);
  const [cursorText, setCursorText] = useState("");

  useEffect(() => {
    const moveCursor = (e: MouseEvent) => {
      gsap.to(cursorRef.current, {
        x: e.clientX,
        y: e.clientY,
        duration: 0.6,
        ease: "power3.out",
      });
      gsap.to(dotRef.current, {
        x: e.clientX,
        y: e.clientY,
        duration: 0.1,
      });
    };

    // Hover en elementos interactivos
    const handleHoverIn = (e: MouseEvent) => {
      const target = e.target as HTMLElement;
      setIsHovering(true);
      const text = target.dataset.cursorText || "";
      setCursorText(text);
    };
    const handleHoverOut = () => {
      setIsHovering(false);
      setCursorText("");
    };

    document.addEventListener("mousemove", moveCursor);
    document.querySelectorAll("a, button, [data-cursor]").forEach(el => {
      el.addEventListener("mouseenter", handleHoverIn);
      el.addEventListener("mouseleave", handleHoverOut);
    });

    return () => {
      document.removeEventListener("mousemove", moveCursor);
    };
  }, []);

  return (
    <>
      {/* El cursor principal (se mueve con lag) */}
      <motion.div
        ref={cursorRef}
        className="fixed top-0 left-0 pointer-events-none z-[9999] -translate-x-1/2 -translate-y-1/2"
        animate={{
          scale: isHovering ? 2.5 : 1,
          backgroundColor: isHovering ? "rgba(139,92,246,0.15)" : "transparent",
        }}
        transition={{ duration: 0.3 }}
      >
        <div className={`w-10 h-10 rounded-full border border-white/40
          flex items-center justify-center`}>
          {cursorText && (
            <span className="text-[9px] font-bold text-white uppercase tracking-wider">
              {cursorText}
            </span>
          )}
        </div>
      </motion.div>

      {/* El dot central (instantáneo) */}
      <div
        ref={dotRef}
        className="fixed top-0 left-0 w-1.5 h-1.5 bg-white rounded-full
          pointer-events-none z-[9999] -translate-x-1/2 -translate-y-1/2"
      />
    </>
  );
}

// Uso en elementos con texto especial:
<div data-cursor-text="Ver más" data-cursor>
  {/* card content */}
</div>
```

Agregar `cursor-none` al `<body>` cuando el cursor personalizado está activo.

---

### PATRÓN 6 — Horizontal Scroll Section: El Carrusel que No Parece Carrusel

Una sección que se desplaza horizontalmente mientras el usuario hace scroll vertical. Genera sensación de "mundo expandido".

```tsx
useLayoutEffect(() => {
  const ctx = gsap.context(() => {
    const cards = gsap.utils.toArray(".h-scroll-card");

    gsap.to(cards, {
      xPercent: -100 * (cards.length - 1),
      ease: "none",
      scrollTrigger: {
        trigger: ".h-scroll-container",
        pin: true,
        scrub: 1,
        snap: 1 / (cards.length - 1), // snap a cada card
        end: () => "+=" + (document.querySelector(".h-scroll-track") as HTMLElement)?.offsetWidth,
      }
    });
  });

  return () => ctx.revert();
}, []);

// HTML:
<section className="h-scroll-container overflow-hidden">
  <div className="h-scroll-track flex" style={{ width: `${cards.length * 100}vw` }}>
    {cards.map((card, i) => (
      <div key={i} className="h-scroll-card w-screen h-screen flex items-center justify-center">
        {/* contenido de cada card */}
      </div>
    ))}
  </div>
</section>
```

---

### PATRÓN 7 — Reveal con Clip-Path: El Descubrimiento Dramático

Elementos que se revelan como si se corriera una cortina — horizontal, vertical, o diagonal.

```tsx
// Reveal de imagen desde izquierda a derecha (como "descorrer una cortina"):
gsap.fromTo(".reveal-image",
  { clipPath: "inset(0 100% 0 0)" },
  {
    clipPath: "inset(0 0% 0 0)",
    duration: 1.2,
    ease: "power4.inOut",
    scrollTrigger: {
      trigger: ".reveal-image",
      start: "top 75%",
      once: true,
    }
  }
);

// Reveal diagonal premium:
gsap.fromTo(".reveal-diagonal",
  { clipPath: "polygon(0 0, 0 0, 0 100%, 0% 100%)" },
  {
    clipPath: "polygon(0 0, 100% 0, 100% 100%, 0 100%)",
    duration: 1.0,
    ease: "power3.inOut",
    scrollTrigger: {
      trigger: ".reveal-diagonal",
      start: "top 80%",
      once: true,
    }
  }
);

// Card que se revela desde el centro:
gsap.fromTo(".reveal-center",
  { clipPath: "inset(50% 50%)" },
  {
    clipPath: "inset(0% 0%)",
    duration: 0.8,
    ease: "power2.out",
    stagger: 0.1,
    scrollTrigger: {
      trigger: ".cards-grid",
      start: "top 75%",
      once: true,
    }
  }
);
```

---

### PATRÓN 8 — Gradient Noise Background: El Fondo que Respira

Un fondo con gradiente animado que se mueve lentamente crea sensación de vida y luxe sin ser distractor.

```tsx
// Versión CSS pura (más performante):
// En globals.css:
// @keyframes gradient-shift {
//   0% { background-position: 0% 50%; }
//   50% { background-position: 100% 50%; }
//   100% { background-position: 0% 50%; }
// }

<div
  className="absolute inset-0"
  style={{
    background: "linear-gradient(-45deg, #0f0f23, #1a0533, #0d1b2a, #0f0f23)",
    backgroundSize: "400% 400%",
    animation: "gradient-shift 12s ease infinite",
  }}
/>

// Versión con noise texture encima (efecto premium):
<div className="absolute inset-0 mix-blend-overlay opacity-[0.03]"
  style={{
    backgroundImage: `url("data:image/svg+xml,%3Csvg viewBox='0 0 256 256' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='noise'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.9' numOctaves='4' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23noise)'/%3E%3C/svg%3E")`,
    backgroundRepeat: "repeat",
    backgroundSize: "256px 256px",
  }}
/>
```

---

### PATRÓN 9 — Scroll Velocity Tilt: Los Elementos Responden a la Velocidad

Los elementos se inclinan o distorsionan según la velocidad del scroll — como si tuvieran inercia física.

```tsx
function VelocityTilt({ children, className }) {
  const elementRef = useRef(null);
  const velocityRef = useRef(0);
  const lastScrollY = useRef(0);

  useEffect(() => {
    const updateVelocity = () => {
      const currentScrollY = window.scrollY;
      velocityRef.current = currentScrollY - lastScrollY.current;
      lastScrollY.current = currentScrollY;

      gsap.to(elementRef.current, {
        skewY: velocityRef.current * 0.05, // factor de inclinación
        duration: 0.5,
        ease: "power3.out",
        overwrite: true,
      });

      requestAnimationFrame(updateVelocity);
    };

    const frame = requestAnimationFrame(updateVelocity);
    return () => cancelAnimationFrame(frame);
  }, []);

  return (
    <div ref={elementRef} className={className}>
      {children}
    </div>
  );
}

// Uso típico en secciones de texto grandes:
<VelocityTilt>
  <h2 className="text-8xl font-black">Tu historia aquí</h2>
</VelocityTilt>
```

---

### PATRÓN 10 — Page Transitions: El Sitio No Tiene Páginas, Tiene Escenas

Las transiciones entre páginas son una de las cosas que más impactan la percepción de premium.

```tsx
// En layout.tsx — el overlay de transición:
function PageTransition({ children }) {
  return (
    <>
      {/* Overlay que cubre la pantalla durante la transición */}
      <motion.div
        className="fixed inset-0 z-[100] bg-black pointer-events-none"
        initial={{ scaleY: 0, transformOrigin: "bottom" }}
        animate={{ scaleY: 0, transformOrigin: "top" }}
        exit={{ scaleY: 1, transformOrigin: "bottom" }}
        transition={{ duration: 0.5, ease: [0.76, 0, 0.24, 1] }}
      />
      <motion.div
        initial={{ opacity: 0 }}
        animate={{ opacity: 1 }}
        exit={{ opacity: 0 }}
        transition={{ duration: 0.3, delay: 0.2 }}
      >
        {children}
      </motion.div>
    </>
  );
}

// En app/layout.tsx con AnimatePresence:
<AnimatePresence mode="wait">
  <PageTransition key={pathname}>
    {children}
  </PageTransition>
</AnimatePresence>
```

---

### PATRÓN 11 — Staggered Grid Reveal: La Entrada que Parece Coreografía

Las grids de cards nunca aparecen todas juntas. Se revelan como una coreografía.

```tsx
// Variante "en ola" (diagonal):
gsap.fromTo(".grid-card",
  {
    opacity: 0,
    y: 60,
    scale: 0.9,
  },
  {
    opacity: 1,
    y: 0,
    scale: 1,
    duration: 0.7,
    ease: "power3.out",
    stagger: {
      amount: 0.8,
      grid: [2, 3], // [filas, columnas] de tu grid
      from: "start", // "start" | "end" | "center" | "random" | "edges"
    },
    scrollTrigger: {
      trigger: ".features-grid",
      start: "top 75%",
      once: true,
    }
  }
);

// Variante "desde el centro" (para grids que quieres destacar):
stagger: {
  amount: 0.6,
  grid: [2, 3],
  from: "center", // las del centro salen primero
}

// Variante "random" (para testimonios, logos — se ve más orgánico):
stagger: {
  amount: 1.0,
  from: "random",
}
```

---

### PATRÓN 12 — Ambient Particles: El Universo Que Envuelve al Usuario

Partículas flotantes que crean ambiente sin ser distractivas. La clave: son del mismo color que el fondo pero ligeramente más visibles.

```tsx
function AmbientParticles({ count = 30, color = "rgba(139,92,246,0.3)" }) {
  const canvasRef = useRef<HTMLCanvasElement>(null);

  useEffect(() => {
    const canvas = canvasRef.current;
    if (!canvas) return;
    const ctx = canvas.getContext("2d");
    if (!ctx) return;

    canvas.width = window.innerWidth;
    canvas.height = window.innerHeight;

    const particles = Array.from({ length: count }, () => ({
      x: Math.random() * canvas.width,
      y: Math.random() * canvas.height,
      size: Math.random() * 2 + 0.5,
      speedX: (Math.random() - 0.5) * 0.3,
      speedY: (Math.random() - 0.5) * 0.3,
      opacity: Math.random() * 0.5 + 0.1,
    }));

    let animFrame: number;
    const animate = () => {
      ctx.clearRect(0, 0, canvas.width, canvas.height);
      particles.forEach(p => {
        p.x += p.speedX;
        p.y += p.speedY;
        if (p.x < 0 || p.x > canvas.width) p.speedX *= -1;
        if (p.y < 0 || p.y > canvas.height) p.speedY *= -1;

        ctx.beginPath();
        ctx.arc(p.x, p.y, p.size, 0, Math.PI * 2);
        ctx.fillStyle = color.replace(")", `, ${p.opacity})`).replace("rgb", "rgba");
        ctx.fill();
      });
      animFrame = requestAnimationFrame(animate);
    };

    animate();
    return () => cancelAnimationFrame(animFrame);
  }, []);

  return (
    <canvas
      ref={canvasRef}
      className="absolute inset-0 pointer-events-none"
    />
  );
}
```

---

## La Arquitectura de Experiencia Completa

Esta es la secuencia de animaciones para un sitio premium completo. No es opcional — es el mínimo.

```
CARGA DE PÁGINA:
├── Preloader (si aplica): 0.8-1.2s máximo, luego reveal del sitio
├── Hero reveal: sequence de 1.5-2s total
│   ├── 0.0s: Fondo / gradiente (ya visible)
│   ├── 0.2s: Eyebrow label (clip-path de abajo)
│   ├── 0.4s: Headline principal (clip-path, línea por línea)
│   ├── 0.9s: Subtítulo (fade-up)
│   ├── 1.1s: CTAs (scale-in con spring)
│   └── 0.5s: Elemento visual (parallax desde abajo, overlap)

SCROLL (cada sección):
├── Sección entra al viewport → revelar headline (clip-path o blur)
├── Sección en viewport → parallax del fondo activo
├── Cards/grid → stagger reveal al entrar
├── Sección sale → fade-out sutil (opcional, no siempre necesario)

INTERACCIONES PERMANENTES:
├── Hover en botones → magnetic + scale + shadow
├── Hover en cards → y: -4, shadow elevada
├── Cursor → custom cursor activo en todo el sitio
├── Scroll rápido → velocity tilt en elementos de texto grandes

SECCIONES ESPECIALES (mínimo 1 por sitio):
├── Pinned storytelling section (los 3 pasos / características)
├── Horizontal scroll section (si hay muchos items)
└── Full-screen reveal section (el "momento WOW" del sitio)
```

---

## El Calibrador: ¿Está al nivel de $10,000?

Antes de mostrar cualquier resultado, pasar por este test:

**Nivel 0 — Sitio gratuito:**
- Aparece el contenido sin animación
- Hover básico de color en links
- Sin transiciones entre páginas

**Nivel 1 — Sitio de $500-1,000:**
- Fade-in al hacer scroll en secciones
- Hover en botones con scale básico
- Tipografía responsive

**Nivel 2 — Sitio de $2,000-5,000:**
- Reveals con timing y stagger
- Parallax en backgrounds
- Custom easing curves
- Hover premium en cards y botones

**Nivel 3 — Sitio de $5,000-10,000:**
- Kinetic typography (clip-path reveals)
- Pinned section storytelling
- Cursor personalizado
- Page transitions
- Gradient backgrounds animados
- Multi-layer parallax

**Nivel 4 — Sitio de $10,000+:**
- Todo lo de nivel 3 +
- Magnetic buttons
- Scroll velocity effects
- Horizontal scroll sections
- Canvas/WebGL ambient effects
- Timing cinematográfico en TODO
- Sin ninguna animación "genérica" — cada movimiento tiene propósito narrativo

**El objetivo de este equipo es siempre Nivel 3 como mínimo, apuntando a Nivel 4.**

---

## Anti-Patrones de Animación (Lo que Arruina el Nivel)

❌ **Fade-in simple en todo** — `opacity: 0 → 1` sin y, scale ni timing especial. Es el `lorem ipsum` de las animaciones.

❌ **Animaciones que tardan demasiado** — más de 1.5s para un elemento individual se siente lento. Cinematográfico ≠ lento. Cinematográfico = preciso.

❌ **Bounce/elastic en sitios serios** — `elastic.out` en un sitio de consultoría premium se siente inadecuado. Reservar para marcas playful/fun.

❌ **Hover con `transition: all 0.3s`** — anima propiedades que no se deben animar (layout). Usar propiedades específicas.

❌ **ScrollTrigger sin `once: true` en reveals** — el elemento se re-anima cada vez que se hace scroll arriba y abajo. Se ve roto.

❌ **Animaciones sin propósito** — un texto que salta, gira y cambia de color sin razón narrativa. Efecto de PowerPoint, no de sitio premium.

❌ **Partículas demasiado visibles** — si las partículas se ven claramente, están al 100% de opacidad. Deben ser sutiles. `opacity: 0.1-0.3` máximo.

❌ **Todos los elementos con el mismo tipo de animación** — si todo hace fade-up, todo se mezcla visualmente. Variar: algunos fade-up, otros clip-path, otros scale-in.

❌ **GSAP en el server en Next.js** — siempre dentro de `useLayoutEffect` con `gsap.context()` y cleanup. Sin esto → errores de hidratación y memory leaks.
