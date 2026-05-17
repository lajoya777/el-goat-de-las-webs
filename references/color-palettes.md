# Paletas de Color Premium — Valores Concretos

## Cómo usar este archivo

Elegir UNA paleta completa según el tipo de marca. Definir las variables antes de construir el primer componente. No mezclar paletas.

---

## PALETA 1 — Dark SaaS / Tech (la más versátil)

Para: SaaS, tecnología, startups, fintech, herramientas profesionales.
Feeling: moderno, confiable, de vanguardia.

```
BACKGROUNDS:
  BG-PRIMARY:   #080808  (negro casi puro — el "vacío" del que emerge el contenido)
  BG-SECONDARY: #0f0f0f  (variación sutil)
  BG-ACCENT:    #0d0521  (azul-violeta muy oscuro para secciones de impacto)

TEXTO:
  text-primary:   #ffffff  (blanco puro para headlines)
  text-secondary: #a1a1aa  (zinc-400 — subtítulos y cuerpo)
  text-muted:     #52525b  (zinc-600 — captions, labels secundarios)

BRAND COLOR (Violeta — el más usado en SaaS premium):
  brand-50:   #f5f3ff
  brand-100:  #ede9fe
  brand-200:  #ddd6fe
  brand-300:  #c4b5fd
  brand-400:  #a78bfa  ← acentos de texto
  brand-500:  #8b5cf6  ← color principal
  brand-600:  #7c3aed  ← CTAs, botones
  brand-700:  #6d28d9  ← hover de botones
  brand-900:  #4c1d95  ← fondos de secciones accent

BORDES:
  border-subtle:  rgba(255,255,255,0.05)   (border-white/5)
  border-medium:  rgba(255,255,255,0.10)   (border-white/10)
  border-brand:   rgba(139,92,246,0.30)    (con color brand)

SOMBRAS:
  shadow-card:    0 0 0 1px rgba(255,255,255,0.05), 0 4px 16px rgba(0,0,0,0.4)
  shadow-hover:   0 20px 60px rgba(0,0,0,0.5), 0 0 0 1px rgba(139,92,246,0.15)
  shadow-brand:   0 20px 40px rgba(124,58,237,0.35)
  shadow-glow:    0 0 80px rgba(124,58,237,0.25)

TAILWIND CONFIG (tailwind.config.ts):
  colors: {
    brand: {
      DEFAULT: '#7c3aed',
      light: '#a78bfa',
      dark: '#6d28d9',
      muted: 'rgba(124,58,237,0.15)',
    }
  }
```

---

## PALETA 2 — Dark Luxury / Premium

Para: moda de lujo, joyería, arquitectura, consultoría de alto nivel, servicios exclusivos.
Feeling: exclusivo, sofisticado, atemporal.

```
BACKGROUNDS:
  BG-PRIMARY:   #0a0a09  (negro con temperatura levemente cálida)
  BG-SECONDARY: #141412  (variación sutil con toque tierra)
  BG-ACCENT:    #1a1508  (oscuro dorado — secciones especiales)

TEXTO:
  text-primary:   #f5f0e8  (blanco cálido — nunca blanco puro en luxury)
  text-secondary: #9c9589  (gris cálido)
  text-muted:     #5c5650  (gris oscuro cálido)

BRAND COLOR (Dorado):
  brand-100:  #fef3c7
  brand-200:  #fde68a
  brand-300:  #fcd34d
  brand-400:  #d4a853  ← acentos sutiles
  brand-500:  #b8924a  ← color principal (dorado apagado, no brillante)
  brand-600:  #9c7a3c  ← hover

BORDES:
  border-subtle:  rgba(245,240,232,0.06)
  border-medium:  rgba(245,240,232,0.12)
  border-brand:   rgba(184,146,74,0.25)

SOMBRAS:
  shadow-brand:   0 20px 40px rgba(184,146,74,0.20)

TIPOGRAFÍA RECOMENDADA:
  Heading: Cormorant Garamond (serif elegante) o Playfair Display
  Body: Jost o DM Sans
```

---

## PALETA 3 — Light Premium / Corporativo

Para: consultoría, legal, finanzas, servicios profesionales, B2B tradicional.
Feeling: confiable, profesional, limpio.

```
BACKGROUNDS:
  BG-PRIMARY:   #ffffff
  BG-SECONDARY: #f8fafc  (slate-50)
  BG-ACCENT:    #f1f5f9  (slate-100 — secciones de contraste sutil)

TEXTO:
  text-primary:   #0f172a  (slate-900 — no negro puro)
  text-secondary: #475569  (slate-600)
  text-muted:     #94a3b8  (slate-400)

BRAND COLOR (Azul corporativo):
  brand-50:   #eff6ff
  brand-100:  #dbeafe
  brand-500:  #3b82f6  ← color principal
  brand-600:  #2563eb  ← CTAs
  brand-700:  #1d4ed8  ← hover
  brand-900:  #1e3a8a  ← texto brand oscuro

BORDES:
  border-subtle:  #e2e8f0  (slate-200)
  border-medium:  #cbd5e1  (slate-300)

SOMBRAS:
  shadow-card:  0 1px 3px rgba(0,0,0,0.08), 0 1px 2px rgba(0,0,0,0.06)
  shadow-hover: 0 10px 40px rgba(0,0,0,0.12)
  shadow-brand: 0 10px 30px rgba(37,99,235,0.20)

TIPOGRAFÍA RECOMENDADA:
  Heading: Inter o Merriweather (serif para autoridad)
  Body: Inter
```

---

## PALETA 4 — Light Warm / Lifestyle & Wellness

Para: salud, bienestar, alimentación, lifestyle, marcas humanas y cálidas.
Feeling: cálido, auténtico, cercano, vivo.

```
BACKGROUNDS:
  BG-PRIMARY:   #fffaf5  (blanco cálido — nunca blanco frío)
  BG-SECONDARY: #fef6ee  (melocotón muy muy sutil)
  BG-ACCENT:    #fff7ed  (orange-50 — warmth)

TEXTO:
  text-primary:   #1c1412  (casi negro, temperatura cálida)
  text-secondary: #78553a  (marrón cálido)
  text-muted:     #b08060  (gris-marrón)

BRAND COLOR (Verde o Naranja — elegir uno):
  -- Verde (salud/naturaleza):
  brand-400:  #4ade80
  brand-500:  #22c55e
  brand-600:  #16a34a

  -- Naranja (energía/creatividad):
  brand-400:  #fb923c
  brand-500:  #f97316
  brand-600:  #ea580c

BORDES:
  border-subtle:  rgba(28,20,18,0.06)
  border-medium:  rgba(28,20,18,0.12)

TIPOGRAFÍA RECOMENDADA:
  Heading: Bricolage Grotesque o Plus Jakarta Sans (expresivo pero legible)
  Body: Plus Jakarta Sans o DM Sans
```

---

## PALETA 5 — Dark Agency / Creativa Bold

Para: agencias creativas, estudios de diseño, productoras, marcas atrevidas.
Feeling: bold, diferente, con actitud, memorable.

```
BACKGROUNDS:
  BG-PRIMARY:   #0c0c0c  (negro)
  BG-SECONDARY: #161616  (gris muy oscuro)
  BG-ACCENT:    negro + elemento de color full saturado

TEXTO:
  text-primary:   #ffffff
  text-secondary: #888888
  text-muted:     #444444

BRAND COLOR (Elegir uno bold — máximo saturación):
  -- Rojo: #ef4444 / hover #dc2626
  -- Amarillo: #eab308 / hover #ca8a04
  -- Verde neón: #22c55e / hover #16a34a
  -- Naranja: #f97316 / hover #ea580c
  -- Cyan: #06b6d4 / hover #0891b2

  Regla: en sitios agency, el color de brand puede usarse a full intensidad
  en elementos específicos (un número gigante, una línea, un botón).
  El resto del sitio es neutral para que el acento explote.

TIPOGRAFÍA RECOMENDADA:
  Heading: Clash Display, Syne, o Space Grotesk (personalidad fuerte)
  Body: DM Sans o Inter
```

---

## Guía de Selección Rápida

```
¿Es una app SaaS o herramienta digital?         → PALETA 1 (Dark Tech)
¿Es una marca de lujo o servicios exclusivos?   → PALETA 2 (Dark Luxury)
¿Es B2B, legal, financiero, o corporativo?      → PALETA 3 (Light Premium)
¿Es salud, bienestar, alimentación, lifestyle?  → PALETA 4 (Light Warm)
¿Es agencia creativa, diseño, producción?       → PALETA 5 (Dark Agency)
¿Es e-commerce de moda?                        → PALETA 2 o 3 según el segmento
¿Es startup early-stage sin brand definido?    → PALETA 1 (más seguro)
```

---

## Temperatura de Color y Mezclas Permitidas

Las paletas son isotérmicas (misma temperatura en todo). Las únicas mezclas permitidas:

**80/20 con propósito:**
- Paleta fría (1) con UN elemento cálido (amber-400 en stars de reviews, por ejemplo)
- Paleta cálida (4) con UN elemento neutro para contraste

**Nunca:**
- Paleta 1 con brand color naranja/rojo (temperatura opuesta sin intención)
- Paleta 2 (luxury dorado) con cyan o verde (temperatura incompatible)
- Mezclar más de 2 colores de marca distintos en el mismo sitio
