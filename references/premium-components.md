# Componentes Premium — Patrones Listos para Adaptar

## Cómo usar este archivo

Estos componentes son la base de construcción. No se copian literalmente — se adaptan al sistema visual del proyecto (colores, tipografía, copy). La estructura, el spacing, y los patrones son los que producen resultados de nivel premium.

Antes de usar: definir las variables del sistema visual (ver `color-palettes.md`) y reemplazar los placeholders.

---

## 1. HERO SECTION — Dark Tech (el más usado)

```tsx
// components/sections/HeroSection.tsx
"use client";
import { useLayoutEffect, useRef } from "react";
import { motion } from "framer-motion";
import { gsap } from "gsap";
import { ArrowRight, Star } from "lucide-react";

export function HeroSection() {
  const containerRef = useRef<HTMLDivElement>(null);

  useLayoutEffect(() => {
    const ctx = gsap.context(() => {
      const tl = gsap.timeline({ delay: 0.2 });
      tl.fromTo(".hero-badge",
        { opacity: 0, y: 20 },
        { opacity: 1, y: 0, duration: 0.5, ease: "power2.out" }
      )
      .fromTo(".hero-line",
        { y: "105%", opacity: 0 },
        { y: "0%", opacity: 1, duration: 0.9, ease: "power4.out", stagger: 0.12 },
        "-=0.2"
      )
      .fromTo(".hero-sub",
        { opacity: 0, y: 16 },
        { opacity: 1, y: 0, duration: 0.7, ease: "power2.out" },
        "-=0.5"
      )
      .fromTo(".hero-ctas",
        { opacity: 0, y: 16 },
        { opacity: 1, y: 0, duration: 0.5, ease: "power2.out" },
        "-=0.4"
      )
      .fromTo(".hero-proof",
        { opacity: 0 },
        { opacity: 1, duration: 0.5 },
        "-=0.3"
      );
    }, containerRef);
    return () => ctx.revert();
  }, []);

  return (
    <section
      ref={containerRef}
      className="relative min-h-screen flex items-center overflow-hidden bg-[#080808]"
    >
      {/* Fondo decorativo — Capa 2 */}
      <div className="pointer-events-none select-none absolute inset-0 z-10">
        <div className="absolute top-1/4 -right-32 w-[600px] h-[600px]
          bg-violet-600/15 rounded-full blur-[120px]" />
        <div className="absolute -bottom-20 -left-20 w-[500px] h-[500px]
          bg-indigo-600/10 rounded-full blur-[100px]" />
        {/* Grid pattern */}
        <div className="absolute inset-0 bg-[linear-gradient(rgba(255,255,255,0.02)_1px,transparent_1px),linear-gradient(90deg,rgba(255,255,255,0.02)_1px,transparent_1px)] bg-[size:64px_64px]" />
      </div>

      {/* Contenido — Capa 3 */}
      <div className="relative z-20 max-w-7xl mx-auto px-6 lg:px-8 py-32 lg:py-40">
        <div className="max-w-4xl">

          {/* Badge / Eyebrow */}
          <div className="hero-badge inline-flex items-center gap-2 px-4 py-2
            rounded-full border border-violet-500/30 bg-violet-500/10
            text-violet-300 text-sm font-medium mb-8">
            <Star className="w-3.5 h-3.5 fill-current" />
            [Eyebrow label — contexto o credencial]
          </div>

          {/* Headline — cada línea en su propio overflow-hidden */}
          <h1 className="text-5xl md:text-6xl lg:text-7xl xl:text-8xl
            font-black leading-[0.92] tracking-tight mb-8">
            <div className="overflow-hidden">
              <span className="hero-line block text-white">
                [Primera línea]
              </span>
            </div>
            <div className="overflow-hidden">
              <span className="hero-line block bg-gradient-to-r
                from-violet-400 to-indigo-400 bg-clip-text text-transparent">
                [Segunda línea — acento]
              </span>
            </div>
            <div className="overflow-hidden">
              <span className="hero-line block text-white/80">
                [Tercera línea]
              </span>
            </div>
          </h1>

          {/* Subtítulo */}
          <p className="hero-sub text-lg md:text-xl text-zinc-400
            leading-relaxed max-w-2xl mb-10">
            [Subtítulo: amplía el headline con el mecanismo o la prueba.
            1-2 frases. Beneficio concreto, no feature.]
          </p>

          {/* CTAs */}
          <div className="hero-ctas flex flex-col sm:flex-row gap-4 mb-12">
            {/* CTA Principal */}
            <motion.a
              href="#"
              className="inline-flex items-center justify-center gap-2
                px-8 py-4 bg-violet-600 hover:bg-violet-500
                text-white font-semibold rounded-xl
                transition-colors duration-200 group"
              whileHover={{ scale: 1.02, boxShadow: "0 20px 40px rgba(124,58,237,0.35)" }}
              whileTap={{ scale: 0.98 }}
              transition={{ type: "spring", stiffness: 400, damping: 25 }}
            >
              [CTA principal — verbo + resultado]
              <ArrowRight className="w-4 h-4 group-hover:translate-x-1 transition-transform" />
            </motion.a>

            {/* CTA Secundario */}
            <motion.a
              href="#"
              className="inline-flex items-center justify-center gap-2
                px-8 py-4 ring-1 ring-white/15 hover:ring-white/30
                text-white/80 hover:text-white font-semibold rounded-xl
                transition-all duration-200"
              whileHover={{ scale: 1.02 }}
              whileTap={{ scale: 0.98 }}
              transition={{ type: "spring", stiffness: 400, damping: 25 }}
            >
              [CTA secundario]
            </motion.a>
          </div>

          {/* Prueba social inline */}
          <div className="hero-proof flex items-center gap-4">
            {/* Avatares apilados */}
            <div className="flex -space-x-2">
              {[1,2,3,4,5].map(i => (
                <div key={i} className="w-8 h-8 rounded-full border-2 border-[#080808]
                  bg-gradient-to-br from-violet-400 to-indigo-600" />
              ))}
            </div>
            <div>
              <div className="flex items-center gap-1 mb-0.5">
                {[1,2,3,4,5].map(i => (
                  <Star key={i} className="w-3 h-3 fill-amber-400 text-amber-400" />
                ))}
              </div>
              <p className="text-zinc-400 text-sm">
                <span className="text-white font-semibold">[X]+ empresas</span> ya lo usan
              </p>
            </div>
          </div>

        </div>
      </div>
    </section>
  );
}
```

---

## 2. FEATURES GRID — 3 columnas con iconos

```tsx
// components/sections/FeaturesSection.tsx
"use client";
import { useRef } from "react";
import { motion } from "framer-motion";

const features = [
  {
    icon: "⚡", // reemplazar con lucide icon o SVG
    title: "[Feature 1 — nombre corto]",
    description: "[Beneficio concreto, no descripción técnica. Máx 2 líneas.]",
  },
  // ... repetir para 6-9 features
];

export function FeaturesSection() {
  return (
    <section className="relative py-24 md:py-32 bg-[#0d0d0d]">
      {/* Decorativo */}
      <div className="pointer-events-none absolute inset-0">
        <div className="absolute top-0 left-1/2 -translate-x-1/2 w-px h-32
          bg-gradient-to-b from-transparent to-violet-500/50" />
      </div>

      <div className="max-w-7xl mx-auto px-6 lg:px-8">
        {/* Header de sección */}
        <div className="text-center max-w-3xl mx-auto mb-16 md:mb-20">
          <p className="text-violet-400 text-sm font-semibold uppercase
            tracking-widest mb-4">
            [Eyebrow — Por qué funciona]
          </p>
          <h2 className="text-3xl md:text-4xl lg:text-5xl font-bold
            text-white leading-tight tracking-tight mb-6">
            [Headline — el beneficio del conjunto, no de las features]
          </h2>
          <p className="text-zinc-400 text-lg leading-relaxed">
            [Subtítulo opcional — amplía sin repetir]
          </p>
        </div>

        {/* Grid */}
        <div className="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6 md:gap-8">
          {features.map((feature, i) => (
            <motion.div
              key={i}
              className="group relative p-8 rounded-2xl border border-white/5
                bg-white/[0.02] hover:bg-white/[0.04]
                transition-colors duration-300"
              initial={{ opacity: 0, y: 40 }}
              whileInView={{ opacity: 1, y: 0 }}
              viewport={{ once: true, margin: "-50px" }}
              transition={{ duration: 0.6, delay: i * 0.08, ease: [0.21, 0.47, 0.32, 0.98] }}
              whileHover={{
                y: -4,
                borderColor: "rgba(139,92,246,0.3)",
                boxShadow: "0 20px 60px rgba(0,0,0,0.3), 0 0 0 1px rgba(139,92,246,0.1)",
              }}
            >
              {/* Glow en hover */}
              <div className="absolute inset-0 rounded-2xl opacity-0
                group-hover:opacity-100 transition-opacity duration-500
                bg-gradient-to-br from-violet-500/5 to-transparent" />

              <div className="relative z-10">
                {/* Icono */}
                <div className="w-12 h-12 rounded-xl bg-violet-500/15
                  border border-violet-500/20 flex items-center justify-center
                  text-2xl mb-6 group-hover:bg-violet-500/20 transition-colors">
                  {feature.icon}
                </div>

                <h3 className="text-white font-semibold text-lg mb-3">
                  {feature.title}
                </h3>
                <p className="text-zinc-400 text-sm leading-relaxed">
                  {feature.description}
                </p>
              </div>
            </motion.div>
          ))}
        </div>
      </div>
    </section>
  );
}
```

---

## 3. SOCIAL PROOF — Testimonials + logos

```tsx
// components/sections/SocialProofSection.tsx
"use client";
import { motion } from "framer-motion";
import { Star, Quote } from "lucide-react";

const testimonials = [
  {
    quote: "[La cita más impactante primero — resultado concreto logrado]",
    name: "[Nombre]",
    role: "[Cargo]",
    company: "[Empresa]",
    avatar: "/avatars/1.jpg",
    stars: 5,
  },
  // ... 2 testimonios más
];

const logos = [
  { name: "Empresa 1", src: "/logos/empresa1.svg" },
  // ...
];

export function SocialProofSection() {
  return (
    <section className="relative py-24 md:py-32 bg-[#080808]">
      <div className="max-w-7xl mx-auto px-6 lg:px-8">

        {/* Logos */}
        <div className="text-center mb-16">
          <p className="text-zinc-500 text-sm uppercase tracking-widest mb-8">
            Confían en nosotros
          </p>
          <div className="flex flex-wrap items-center justify-center gap-8 md:gap-12">
            {logos.map((logo, i) => (
              <motion.img
                key={i}
                src={logo.src}
                alt={logo.name}
                className="h-7 opacity-30 hover:opacity-60 transition-opacity
                  filter grayscale"
                initial={{ opacity: 0 }}
                whileInView={{ opacity: 0.3 }}
                viewport={{ once: true }}
                transition={{ duration: 0.5, delay: i * 0.08 }}
              />
            ))}
          </div>
        </div>

        {/* Header */}
        <div className="text-center max-w-2xl mx-auto mb-16">
          <h2 className="text-3xl md:text-4xl lg:text-5xl font-bold
            text-white leading-tight tracking-tight">
            [Headline de resultados — lo que logran los clientes]
          </h2>
        </div>

        {/* Testimonials grid */}
        <div className="grid grid-cols-1 md:grid-cols-3 gap-6">
          {testimonials.map((t, i) => (
            <motion.div
              key={i}
              className="relative p-8 rounded-2xl border border-white/5
                bg-white/[0.02]"
              initial={{ opacity: 0, y: 30 }}
              whileInView={{ opacity: 1, y: 0 }}
              viewport={{ once: true }}
              transition={{ duration: 0.6, delay: i * 0.1 }}
            >
              <Quote className="w-8 h-8 text-violet-500/40 mb-6" />

              {/* Stars */}
              <div className="flex gap-1 mb-4">
                {Array.from({ length: t.stars }).map((_, j) => (
                  <Star key={j} className="w-4 h-4 fill-amber-400 text-amber-400" />
                ))}
              </div>

              <blockquote className="text-zinc-300 text-sm leading-relaxed mb-6">
                "{t.quote}"
              </blockquote>

              <div className="flex items-center gap-3">
                <img
                  src={t.avatar}
                  alt={t.name}
                  className="w-10 h-10 rounded-full object-cover"
                />
                <div>
                  <p className="text-white text-sm font-semibold">{t.name}</p>
                  <p className="text-zinc-500 text-xs">{t.role} · {t.company}</p>
                </div>
              </div>
            </motion.div>
          ))}
        </div>

      </div>
    </section>
  );
}
```

---

## 4. PRICING — Con anclaje y plan destacado

```tsx
// components/sections/PricingSection.tsx
"use client";
import { motion } from "framer-motion";
import { Check, Zap } from "lucide-react";

const plans = [
  {
    name: "Starter",
    price: "XX",
    description: "[Para quién es este plan]",
    features: ["Feature 1", "Feature 2", "Feature 3"],
    cta: "Comenzar gratis",
    highlighted: false,
  },
  {
    name: "Pro",
    price: "XX",
    description: "[El plan más popular — para el caso de uso principal]",
    features: ["Todo de Starter", "Feature avanzada 1", "Feature avanzada 2", "Soporte prioritario"],
    cta: "Comenzar ahora",
    highlighted: true, // este se destaca
  },
  {
    name: "Enterprise",
    price: "Custom",
    description: "[Para equipos y empresas con necesidades específicas]",
    features: ["Todo de Pro", "SLA garantizado", "Onboarding dedicado", "API ilimitada"],
    cta: "Hablar con ventas",
    highlighted: false,
  },
];

export function PricingSection() {
  return (
    <section className="relative py-24 md:py-32 bg-[#0d0d0d]">
      <div className="max-w-7xl mx-auto px-6 lg:px-8">

        <div className="text-center max-w-2xl mx-auto mb-16">
          <p className="text-violet-400 text-sm font-semibold uppercase tracking-widest mb-4">
            Inversión
          </p>
          <h2 className="text-3xl md:text-4xl lg:text-5xl font-bold
            text-white leading-tight tracking-tight mb-6">
            Simple y transparente
          </h2>
          <p className="text-zinc-400 text-lg">
            Sin sorpresas. Sin costos ocultos. Cancela cuando quieras.
          </p>
        </div>

        <div className="grid grid-cols-1 md:grid-cols-3 gap-6 md:gap-8 items-stretch">
          {plans.map((plan, i) => (
            <motion.div
              key={i}
              className={`relative p-8 rounded-2xl flex flex-col
                ${plan.highlighted
                  ? "bg-violet-600 border border-violet-500 shadow-[0_0_80px_rgba(124,58,237,0.3)]"
                  : "border border-white/5 bg-white/[0.02]"
                }`}
              initial={{ opacity: 0, y: 30 }}
              whileInView={{ opacity: 1, y: 0 }}
              viewport={{ once: true }}
              transition={{ duration: 0.5, delay: i * 0.1 }}
            >
              {/* Badge "Más popular" */}
              {plan.highlighted && (
                <div className="absolute -top-4 left-1/2 -translate-x-1/2">
                  <span className="inline-flex items-center gap-1.5 px-4 py-1.5
                    bg-amber-400 text-amber-900 text-xs font-bold rounded-full">
                    <Zap className="w-3 h-3 fill-current" />
                    Más popular
                  </span>
                </div>
              )}

              <div>
                <h3 className={`text-lg font-semibold mb-1
                  ${plan.highlighted ? "text-white" : "text-white"}`}>
                  {plan.name}
                </h3>
                <p className={`text-sm mb-6
                  ${plan.highlighted ? "text-violet-200" : "text-zinc-400"}`}>
                  {plan.description}
                </p>

                <div className="mb-8">
                  <span className={`text-5xl font-black
                    ${plan.highlighted ? "text-white" : "text-white"}`}>
                    {plan.price === "Custom" ? "" : "$"}{plan.price}
                  </span>
                  {plan.price !== "Custom" && (
                    <span className={`text-sm ml-1
                      ${plan.highlighted ? "text-violet-200" : "text-zinc-400"}`}>
                      /mes
                    </span>
                  )}
                  {plan.price === "Custom" && (
                    <span className={`text-2xl font-bold
                      ${plan.highlighted ? "text-white" : "text-white"}`}>
                      A medida
                    </span>
                  )}
                </div>

                <ul className="space-y-3 mb-8">
                  {plan.features.map((f, j) => (
                    <li key={j} className="flex items-center gap-3">
                      <Check className={`w-4 h-4 flex-shrink-0
                        ${plan.highlighted ? "text-violet-200" : "text-violet-400"}`} />
                      <span className={`text-sm
                        ${plan.highlighted ? "text-violet-100" : "text-zinc-300"}`}>
                        {f}
                      </span>
                    </li>
                  ))}
                </ul>
              </div>

              <div className="mt-auto">
                <motion.a
                  href="#"
                  className={`w-full inline-flex items-center justify-center
                    px-6 py-3.5 rounded-xl font-semibold text-sm
                    transition-all duration-200
                    ${plan.highlighted
                      ? "bg-white text-violet-700 hover:bg-violet-50"
                      : "border border-white/15 text-white hover:border-white/30"
                    }`}
                  whileHover={{ scale: 1.02 }}
                  whileTap={{ scale: 0.98 }}
                >
                  {plan.cta}
                </motion.a>
              </div>
            </motion.div>
          ))}
        </div>

        {/* Garantía */}
        <p className="text-center text-zinc-500 text-sm mt-8">
          🔒 14 días de prueba gratis · Sin tarjeta de crédito · Cancela cuando quieras
        </p>

      </div>
    </section>
  );
}
```

---

## 5. FAQ — Accordion premium

```tsx
// components/sections/FAQSection.tsx
"use client";
import { useState } from "react";
import { motion, AnimatePresence } from "framer-motion";
import { Plus } from "lucide-react";

const faqs = [
  {
    q: "[Pregunta 1 — la objeción más común]",
    a: "[Respuesta directa que elimina la objeción. Concreto, sin rodeos.]",
  },
  // ... 5-8 preguntas
];

export function FAQSection() {
  const [open, setOpen] = useState<number | null>(0);

  return (
    <section className="relative py-24 md:py-32 bg-[#080808]">
      <div className="max-w-3xl mx-auto px-6 lg:px-8">

        <div className="text-center mb-16">
          <h2 className="text-3xl md:text-4xl font-bold text-white
            leading-tight tracking-tight mb-4">
            Preguntas frecuentes
          </h2>
          <p className="text-zinc-400">
            ¿No encuentras lo que buscas?{" "}
            <a href="#" className="text-violet-400 hover:text-violet-300 underline">
              Escríbenos
            </a>
          </p>
        </div>

        <div className="space-y-3">
          {faqs.map((faq, i) => (
            <div
              key={i}
              className={`rounded-xl border transition-colors duration-200
                ${open === i
                  ? "border-violet-500/30 bg-violet-500/5"
                  : "border-white/5 bg-white/[0.02] hover:border-white/10"
                }`}
            >
              <button
                onClick={() => setOpen(open === i ? null : i)}
                className="w-full flex items-center justify-between
                  p-6 text-left gap-4"
              >
                <span className={`font-medium text-sm md:text-base
                  ${open === i ? "text-white" : "text-zinc-300"}`}>
                  {faq.q}
                </span>
                <motion.div
                  animate={{ rotate: open === i ? 45 : 0 }}
                  transition={{ duration: 0.2 }}
                  className="flex-shrink-0"
                >
                  <Plus className={`w-5 h-5
                    ${open === i ? "text-violet-400" : "text-zinc-500"}`} />
                </motion.div>
              </button>

              <AnimatePresence>
                {open === i && (
                  <motion.div
                    initial={{ height: 0, opacity: 0 }}
                    animate={{ height: "auto", opacity: 1 }}
                    exit={{ height: 0, opacity: 0 }}
                    transition={{ duration: 0.3, ease: "easeInOut" }}
                    className="overflow-hidden"
                  >
                    <p className="px-6 pb-6 text-zinc-400 text-sm leading-relaxed">
                      {faq.a}
                    </p>
                  </motion.div>
                )}
              </AnimatePresence>
            </div>
          ))}
        </div>

      </div>
    </section>
  );
}
```

---

## 6. CTA FINAL — El cierre que convierte

```tsx
// components/sections/CTASection.tsx
"use client";
import { motion } from "framer-motion";
import { ArrowRight } from "lucide-react";

export function CTASection() {
  return (
    <section className="relative py-24 md:py-32 overflow-hidden bg-[#080808]">
      {/* Fondo impactante para el cierre */}
      <div className="pointer-events-none absolute inset-0">
        <div className="absolute inset-0 bg-gradient-to-br
          from-violet-950/50 via-transparent to-indigo-950/30" />
        <div className="absolute top-1/2 left-1/2 -translate-x-1/2 -translate-y-1/2
          w-[600px] h-[600px] bg-violet-600/20 rounded-full blur-[100px]" />
      </div>

      <div className="relative z-10 max-w-4xl mx-auto px-6 lg:px-8 text-center">
        <motion.div
          initial={{ opacity: 0, y: 30 }}
          whileInView={{ opacity: 1, y: 0 }}
          viewport={{ once: true }}
          transition={{ duration: 0.7 }}
        >
          <h2 className="text-4xl md:text-5xl lg:text-6xl font-black
            text-white leading-tight tracking-tight mb-6">
            [El último argumento — por qué actuar ahora]
          </h2>
          <p className="text-zinc-400 text-lg md:text-xl mb-10 max-w-2xl mx-auto">
            [Subtítulo — refuerza la garantía o elimina la última objeción]
          </p>

          <div className="flex flex-col sm:flex-row gap-4 justify-center">
            <motion.a
              href="#"
              className="inline-flex items-center justify-center gap-2
                px-10 py-5 bg-violet-600 hover:bg-violet-500
                text-white font-semibold rounded-xl text-lg
                transition-colors duration-200 group"
              whileHover={{
                scale: 1.03,
                boxShadow: "0 25px 50px rgba(124,58,237,0.4)",
              }}
              whileTap={{ scale: 0.97 }}
              transition={{ type: "spring", stiffness: 400, damping: 25 }}
            >
              [CTA — el más importante del sitio]
              <ArrowRight className="w-5 h-5 group-hover:translate-x-1 transition-transform" />
            </motion.a>
          </div>

          <p className="text-zinc-500 text-sm mt-6">
            [Garantía o reassurance — "Sin tarjeta", "Cancela cuando quieras", etc.]
          </p>
        </motion.div>
      </div>
    </section>
  );
}
```

---

## 7. FOOTER — Premium y funcional

```tsx
// components/layout/Footer.tsx
import Link from "next/link";

const footerLinks = {
  Producto: ["Features", "Pricing", "Changelog", "Roadmap"],
  Empresa: ["About", "Blog", "Careers", "Press"],
  Legal: ["Privacy", "Terms", "Cookies"],
  Recursos: ["Docs", "API", "Status", "Support"],
};

export function Footer() {
  return (
    <footer className="bg-[#050505] border-t border-white/5">
      <div className="max-w-7xl mx-auto px-6 lg:px-8 py-16">
        <div className="grid grid-cols-2 md:grid-cols-5 gap-8 mb-16">

          {/* Brand */}
          <div className="col-span-2 md:col-span-1">
            <Link href="/" className="text-white font-bold text-xl">
              [Logo]
            </Link>
            <p className="text-zinc-500 text-sm mt-4 leading-relaxed max-w-[200px]">
              [Tagline de 1 línea — qué hace la marca]
            </p>
            {/* Social links */}
            <div className="flex gap-3 mt-6">
              {/* Iconos de redes sociales */}
            </div>
          </div>

          {/* Links */}
          {Object.entries(footerLinks).map(([category, links]) => (
            <div key={category}>
              <h4 className="text-white text-sm font-semibold mb-4">{category}</h4>
              <ul className="space-y-3">
                {links.map(link => (
                  <li key={link}>
                    <Link href="#"
                      className="text-zinc-500 hover:text-zinc-300 text-sm
                        transition-colors duration-200">
                      {link}
                    </Link>
                  </li>
                ))}
              </ul>
            </div>
          ))}
        </div>

        {/* Bottom bar */}
        <div className="border-t border-white/5 pt-8 flex flex-col md:flex-row
          items-center justify-between gap-4">
          <p className="text-zinc-600 text-sm">
            © {new Date().getFullYear()} [Empresa]. Todos los derechos reservados.
          </p>
          <div className="flex items-center gap-2">
            <div className="w-2 h-2 rounded-full bg-green-400 animate-pulse" />
            <span className="text-zinc-600 text-sm">Todos los sistemas operativos</span>
          </div>
        </div>
      </div>
    </footer>
  );
}
```

---

## 8. STATS — Números de impacto animados

```tsx
// components/sections/StatsSection.tsx
"use client";
import { useEffect, useRef, useState } from "react";

const stats = [
  { value: 2847, suffix: "+", label: "[Lo que este número demuestra]" },
  { value: 99, suffix: "%", label: "[Métrica de calidad o satisfacción]" },
  { value: 4.9, suffix: "/5", label: "[Rating de reviews]", decimal: true },
  { value: 3, prefix: "<", suffix: "s", label: "[Tiempo de algo relevante]" },
];

function AnimatedNumber({ value, suffix = "", prefix = "", decimal = false, inView }) {
  const [display, setDisplay] = useState(0);

  useEffect(() => {
    if (!inView) return;
    const start = 0;
    const duration = 2000;
    const startTime = Date.now();

    const tick = () => {
      const elapsed = Date.now() - startTime;
      const progress = Math.min(elapsed / duration, 1);
      const eased = 1 - Math.pow(1 - progress, 3); // ease out cubic
      const current = start + (value - start) * eased;
      setDisplay(decimal ? parseFloat(current.toFixed(1)) : Math.round(current));
      if (progress < 1) requestAnimationFrame(tick);
    };
    requestAnimationFrame(tick);
  }, [inView, value]);

  return (
    <span>{prefix}{display}{suffix}</span>
  );
}

export function StatsSection() {
  const [inView, setInView] = useState(false);
  const ref = useRef(null);

  useEffect(() => {
    const observer = new IntersectionObserver(
      ([entry]) => { if (entry.isIntersecting) setInView(true); },
      { threshold: 0.5 }
    );
    if (ref.current) observer.observe(ref.current);
    return () => observer.disconnect();
  }, []);

  return (
    <section ref={ref} className="py-20 md:py-28 bg-[#0d0d0d]">
      <div className="max-w-7xl mx-auto px-6 lg:px-8">
        <div className="grid grid-cols-2 lg:grid-cols-4 gap-8 md:gap-12">
          {stats.map((stat, i) => (
            <div key={i} className="text-center">
              <div className="text-4xl md:text-5xl font-black text-white mb-2">
                <AnimatedNumber {...stat} inView={inView} />
              </div>
              <p className="text-zinc-400 text-sm">{stat.label}</p>
            </div>
          ))}
        </div>
      </div>
    </section>
  );
}
```

---

## Reglas de Adaptación

Al adaptar cualquiera de estos componentes:

1. **Reemplazar colores** — `violet-*` → el color brand del proyecto
2. **Reemplazar backgrounds** — `#080808` / `#0d0d0d` → los 3 valores BG del sistema
3. **Nunca cambiar el spacing** — `p-8`, `py-24`, `gap-6` son los valores correctos. Solo cambiar si hay razón narrativa
4. **Agregar las animaciones cinematográficas** de `cinematic-animations.md` DESPUÉS de tener la estructura correcta
5. **El copy** siempre entra después del layout — nunca dejar placeholders en producción
