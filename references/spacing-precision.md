# Precisión de Espaciado — Anti-Patrones y Reglas de Clearance

## Principio Rector

El espaciado no es decorativo. Es arquitectura. Un elemento mal posicionado destruye la percepción de calidad del sitio entero — más que cualquier color o fuente equivocada. El ojo humano detecta instantáneamente cuando algo "está apretado" o "choca", aunque el usuario no sepa articularlo.

**La regla de oro:** Si un elemento toca otro — visual o perceptualmente — hay un error de diseño.

---

## Anti-Patrones Prohibidos — NUNCA hacer esto

### Categoría 1: Texto que colisiona

❌ **Texto que toca el borde de su contenedor**
```
┌──────────────────────────────┐
│Texto que empieza aquí mismo  │  ← PROHIBIDO
└──────────────────────────────┘
```
✅ **Correcto:** Mínimo `px-6` en mobile, `px-8` en desktop para cualquier card o contenedor.

❌ **Headline que toca o superpone un divider o línea decorativa**
- Mínimo `mb-6` entre el último elemento de una sección y cualquier elemento divisorio
- Mínimo `pt-6` entre un divider y el primer elemento de la siguiente sección

❌ **Texto de dos elementos distintos que se aproximan a menos de 24px verticalmente**
- Entre párrafo de una sección y el título de la siguiente: mínimo `gap` de `mt-16 md:mt-24`
- Nunca confundir el `padding` de la sección con el `margin` entre elementos internos

❌ **Labels o captions que tocan el elemento al que describen**
- Siempre `mt-3` o `mt-4` entre una imagen y su caption
- Nunca `mt-1` o `mt-0` — se ve urgente y barato

---

### Categoría 2: Elementos que se superponen sin intención

❌ **Z-index sin arquitectura** — capas que se pisan accidentalmente
Sistema de Z-index obligatorio:
```
z-0    → Fondo / backgrounds estáticos
z-10   → Elementos de contenido base
z-20   → Cards, elementos interactivos
z-30   → Elementos flotantes, tooltips
z-40   → Modales, drawers, overlays
z-50   → Navigation, headers fijos
z-[999] → Solo para modales críticos y toasts
```
NUNCA usar `z-[9999]` o valores arbitrarios sin documentar por qué.

❌ **Elementos decorativos que se superponen al texto**
- Partículas, blobs, gradientes decorativos: siempre `z-0` o `z-10`, contenido siempre `z-20`+
- Los elementos de fondo NUNCA deben reducir la legibilidad del texto

❌ **Sticky headers que cubren el primer elemento de la página al cargar**
- Siempre agregar `scroll-mt-[altura del header]` a las secciones con anchor links
- El hero debe tener `padding-top` que compense el header fijo

---

### Categoría 3: Contenedores rotos

❌ **Overflow horizontal en mobile**
- NUNCA `width: 100vw` en elementos que tengan padding de body — usa `width: 100%`
- Revisar siempre con `overflow-x: hidden` en `body`, pero sin usarlo para esconder el problema
- Imágenes: siempre `max-w-full` o `w-full object-cover`

❌ **Distintos max-widths en secciones adyacentes**
```
Sección A: max-w-6xl ← ancla en 1152px
Sección B: max-w-7xl ← ancla en 1280px
Sección C: max-w-5xl ← ancla en 1024px
```
Se ve inconsistente. Definir UN max-width para contenido principal (`max-w-7xl`) y respetarlo. Variaciones solo en secciones full-bleed intencionales.

❌ **Grids que no respetan el gutter del contenedor padre**
- Un grid dentro de un container con `px-6` NO debe tener elementos que lleguen al borde del viewport
- Siempre el grid hereda el padding del container padre

❌ **Cards de diferente altura en la misma fila sin alineación**
- Grids de cards: usar `items-stretch` siempre
- El contenido interno de la card debe crecer: `flex flex-col` + `flex-1` en el área de contenido

---

### Categoría 4: Espaciado inconsistente

❌ **Mezclar unidades de espaciado arbitrariamente**
No usar `mt-3` aquí, `mt-7` allá, `mt-5` más abajo sin razón. El espaciado sigue una escala.

**Escala de espaciado interno (dentro de componentes):**
```
Espacio mínimo entre elementos relacionados:  gap-2 (8px)
Espacio entre elementos del mismo grupo:      gap-4 (16px)
Espacio entre grupos distintos:               gap-6 md:gap-8 (24-32px)
Espacio entre secciones de un componente:     gap-8 md:gap-12 (32-48px)
```

**Escala de espaciado de sección (entre secciones):**
```
Sección normal:    py-16 md:py-24 lg:py-32
Sección hero:      py-24 md:py-32 lg:py-40
Sección compacta:  py-12 md:py-16
NUNCA menos de:    py-10 (40px) en cualquier sección
```

❌ **Botones con padding interno ridículo**
```
Incorrecto: px-3 py-1  ← se ve como link, no botón
Correcto:   px-6 py-3  ← CTA secundario
Correcto:   px-8 py-4  ← CTA principal
Correcto:   px-10 py-5 ← CTA hero / de alta jerarquía
```
El padding del botón comunica su importancia. Un CTA principal debe sentirse "generoso".

---

## Sistema de Clearance Mínimo por Elemento

### Texto contra fondos oscuros/imágenes
- Siempre overlay si hay texto sobre imagen: mínimo `bg-black/40` o gradiente
- Nunca texto directo sobre imagen sin garantía de contraste WCAG AA (4.5:1)
- Test visual: el texto debe ser legible aunque la imagen cambie

### Iconos y texto adyacente
```
Icono pequeño (16-20px) + texto: gap-2
Icono mediano (24px) + texto:   gap-3
Icono grande (32px+) + texto:   gap-4
```

### Badges y labels sobre cards
- Siempre posicionados con padding respecto al borde: `top-4 left-4` mínimo, nunca `top-0 left-0`
- Si hay múltiples badges, `gap-2` entre ellos

### Elementos flotantes (tooltips, popovers)
- Offset mínimo del elemento trigger: 8px (`offset-8` o `translateY(-8px)`)
- Nunca superponer directamente el elemento que los invoca

### Dividers y líneas decorativas
- Siempre `my-12 md:my-16` alrededor de un `<hr>` o divider
- Nunca `my-4` — se ve como error tipográfico

---

## El Test Visual de "Caro vs Barato"

Antes de entregar cualquier componente, hacer este test mental:

**Señales de que se ve BARATO:**
- [ ] Texto que respira menos de 24px desde el borde de su contenedor
- [ ] Dos elementos de texto con menos de 16px entre ellos sin ser del mismo grupo
- [ ] Un CTA con menos de `px-6 py-3`
- [ ] Una card sin sombra o con sombra demasiado dura (sin blur)
- [ ] Elementos de distintos tamaños en el mismo grid sin criterio de proporción
- [ ] Imágenes sin `aspect-ratio` fijo — se deforman en responsive
- [ ] Border-radius inconsistente (unas cosas `rounded`, otras `rounded-xl`, otras `rounded-full` sin sistema)

**Señales de que se ve CARO:**
- [ ] Cada elemento tiene "aire" visible alrededor
- [ ] Los grupos de contenido tienen separación clara de otros grupos
- [ ] Los CTAs son generosos en tamaño y padding
- [ ] Las sombras son suaves y tienen profundidad (múltiples capas)
- [ ] El border-radius sigue un sistema consistente
- [ ] Las imágenes siempre tienen aspect-ratio fijo y `object-cover`
- [ ] Los iconos y el texto siempre están alineados visualmente (no solo con `items-center` de flexbox — también verificar la alineación óptica)

---

## Reglas de Overflow y Clipping Intencional

Cuando un elemento INTENCIONALMENTE sale de su contenedor (efecto premium de imagen que "rompe" la grilla):
```tsx
// Correcto: overflow controlado con clase en contenedor padre
<section className="overflow-hidden">
  <div className="relative">
    <img className="absolute -right-12 top-0 w-96" /> {/* Sale intencionalmente */}
  </div>
</section>
```

El padre SIEMPRE tiene `overflow-hidden` cuando hay elementos que salen del contenedor intencionalmente. Sin esto, el elemento crea scroll horizontal y destruye la experiencia mobile.

---

## Checklist de Spacing antes de entregar

```
ELEMENTOS:
□ Ningún texto toca el borde de su contenedor (mínimo px-6)
□ Ningún elemento está a menos de 24px de un divider o borde de sección
□ Todos los CTAs tienen al menos px-6 py-3
□ Todos los grids usan gap-6 md:gap-8 mínimo
□ Las cards tienen p-6 md:p-8 interno mínimo

CONTENEDORES:
□ Un solo max-width principal en todo el sitio (max-w-7xl)
□ Padding consistente: px-6 lg:px-8 en todos los containers
□ No hay overflow-x en ningún viewport
□ Las imágenes tienen aspect-ratio fijo

JERARQUÍA:
□ Z-index sigue la arquitectura definida
□ Elementos decorativos nunca tapan contenido
□ Headers fijos no cubren contenido al hacer anchor scroll

CONSISTENCIA:
□ Border-radius sigue un sistema (no mezclar rounded-md y rounded-2xl sin criterio)
□ El espaciado entre secciones es uniforme (misma escala)
□ Las sombras siguen un sistema de profundidad
```
