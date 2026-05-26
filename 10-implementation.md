# 10 · Guía de Implementación — PROMETEO
## De APP_ESTRUCTURAS a PROMETEO

Esta guía detalla los pasos técnicos para transformar la app actual
en la plataforma PROMETEO con la nueva identidad de marca.

---

## Resumen de cambios

| Área | Estado actual | Estado PROMETEO |
|------|--------------|-----------------|
| Nombre | APP_ESTRUCTURAS | PROMETEO |
| Fuentes | Inter + JetBrains Mono | Space Grotesk + Inter + JetBrains Mono |
| Colores | Grafito/negro premium | Midnight/Ember/Celestial/Divine |
| Componentes | Tailwind crudo | shadcn/ui + Radix |
| Animaciones | CSS transitions | Framer Motion |
| Gradientes | Ninguno notable | Sistema completo (Hero/Fire/Divine) |
| Logo | Texto plano | Símbolo + wordmark PROMETEO |

---

## Fase 1 — Fundamentos (1-2 días)

### 1.1 Instalar dependencias

```bash
cd frontend

# shadcn/ui
npx shadcn@latest init
# Opciones: Style: New York · Color: Slate · CSS variables: Yes

# Componentes básicos
npx shadcn@latest add button card badge input label select
npx shadcn@latest add dialog sheet command tooltip separator
npx shadcn@latest add skeleton progress alert toast tabs
npx shadcn@latest add dropdown-menu popover avatar

# Framer Motion
npm install framer-motion

# Utilidades (probablemente ya instaladas con shadcn)
npm install class-variance-authority clsx tailwind-merge
```

### 1.2 Actualizar fuentes en index.html

```html
<!-- frontend/index.html — reemplazar o agregar en <head> -->
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@300;400;500;600;700&family=Inter:wght@400;500;600&family=JetBrains+Mono:wght@400;500&display=swap" rel="stylesheet">
```

### 1.3 Actualizar tailwind.config.ts

```ts
// frontend/tailwind.config.ts — configuración PROMETEO completa
import type { Config } from 'tailwindcss'

const config: Config = {
  darkMode: ['class'],
  content: ['./index.html', './src/**/*.{ts,tsx}'],
  theme: {
    extend: {
      fontFamily: {
        display: ['Space Grotesk', 'system-ui', 'sans-serif'],
        sans:    ['Inter', 'system-ui', 'sans-serif'],
        mono:    ['JetBrains Mono', 'Consolas', 'monospace'],
      },
      colors: {
        midnight: '#050A18',
        abyss:    '#0D1526',
        forge:    '#1A2540',
        anvil:    '#1E2D4A',
        steel:    '#243352',
        smoke:    '#2D3D5C',
        pure:     '#F9FAFB',

        ember: {
          950:     '#431407',
          900:     '#7C2D12',
          700:     '#C2410C',
          DEFAULT: '#EA580C',
          500:     '#F97316',
          400:     '#FB923C',
          100:     '#FFEDD5',
        },
        celestial: {
          900:     '#1E3A8A',
          DEFAULT: '#3B82F6',
          400:     '#60A5FA',
          100:     '#DBEAFE',
        },
        divine: {
          900:     '#4C1D95',
          DEFAULT: '#7C3AED',
          300:     '#A78BFA',
          100:     '#EDE9FE',
        },
        gold: {
          DEFAULT: '#F59E0B',
          400:     '#FBBF24',
          100:     '#FEF3C7',
        },
      },
      backgroundImage: {
        'gradient-fire':    'linear-gradient(135deg, #C2410C 0%, #EA580C 40%, #F97316 100%)',
        'gradient-divine':  'linear-gradient(135deg, #7C3AED 0%, #3B82F6 100%)',
        'gradient-cosmic':  'linear-gradient(145deg, #1A2540 0%, #0D1526 100%)',
        'gradient-gold':    'linear-gradient(135deg, #B45309 0%, #F59E0B 100%)',
        'gradient-aurora':  'linear-gradient(135deg, #EA580C 0%, #7C3AED 50%, #3B82F6 100%)',
      },
      borderRadius: {
        '4xl': '2rem',
        '5xl': '2.5rem',
      },
      animation: {
        'shimmer': 'shimmer 1.5s ease-in-out infinite',
        'fire':    'fireShimmer 3s ease infinite',
        'pulse-ember': 'pulseEmber 2s ease-in-out infinite',
      },
      keyframes: {
        shimmer: {
          '0%':   { backgroundPosition: '-200% 0' },
          '100%': { backgroundPosition: '200% 0' },
        },
        fireShimmer: {
          '0%, 100%': { backgroundPosition: '0% 50%' },
          '50%':      { backgroundPosition: '100% 50%' },
        },
        pulseEmber: {
          '0%, 100%': { boxShadow: '0 0 0 0 rgba(234,88,12,0)' },
          '50%':      { boxShadow: '0 0 20px 4px rgba(234,88,12,0.2)' },
        },
      },
    },
  },
  plugins: [require('tailwindcss-animate')],
}
export default config
```

### 1.4 Actualizar index.css con variables PROMETEO

Ver sección completa en `02-colors.md` — CSS Custom Properties.
Reemplazar `:root` completo con las variables PROMETEO.

### 1.5 Crear src/lib/motion.ts

Copiar el contenido completo de `08-animations.md` (sección de código).

---

## Fase 2 — Renombramiento (2-3 horas)

### 2.1 Cambiar nombre en package.json y vite.config

```json
// frontend/package.json
{
  "name": "prometeo",
  "version": "1.0.0",
  ...
}
```

### 2.2 Actualizar título del HTML

```html
<!-- frontend/index.html -->
<title>PROMETEO — Diseño Estructural NSR-10</title>
<meta name="description" content="Plataforma de diseño estructural para ingenieros colombianos. NSR-10 / ACI 318-19.">
```

### 2.3 Actualizar logo en Topbar y Sidebar

```tsx
// En Topbar.tsx y Sidebar.tsx — reemplazar el texto de marca
<div className="flex items-center gap-2.5">
  {/* Símbolo SVG del logo */}
  <svg width="28" height="28" viewBox="0 0 48 48" fill="none">
    <defs>
      <linearGradient id="fire" x1="0%" y1="100%" x2="100%" y2="0%">
        <stop offset="0%" stopColor="#EA580C"/>
        <stop offset="100%" stopColor="#F59E0B"/>
      </linearGradient>
      <linearGradient id="struct" x1="0%" y1="0%" x2="0%" y2="100%">
        <stop offset="0%" stopColor="#3B82F6"/>
        <stop offset="100%" stopColor="#7C3AED"/>
      </linearGradient>
    </defs>
    <path d="M24 2 L42 12 L42 36 L24 46 L6 36 L6 12 Z"
          fill="none" stroke="url(#struct)" strokeWidth="2"/>
    <rect x="22" y="14" width="4" height="20" fill="url(#struct)" opacity="0.8"/>
    <rect x="14" y="11" width="20" height="4" rx="1" fill="url(#struct)"/>
    <rect x="14" y="33" width="20" height="4" rx="1" fill="url(#struct)"/>
    <path d="M24 10 C24 10 18 16 20 22 C21 25 23 24 24 28 C25 24 27 25 28 22 C30 16 24 10 24 10 Z"
          fill="url(#fire)"/>
  </svg>

  <span className="font-display text-lg font-bold tracking-widest text-pure uppercase">
    PROMETEO
  </span>
</div>
```

---

## Fase 3 — Componentes prioritarios (3-5 días)

### 3.1 AppShell — Fondo hero

```tsx
// AppShell.tsx — agregar fondo PROMETEO
<div className="min-h-screen bg-prometeo-hero">
  {/* o simplemente: */}
  <div
    className="min-h-screen"
    style={{
      background: `
        radial-gradient(ellipse 80% 60% at 50% -20%, rgba(124,58,237,0.12), transparent 60%),
        linear-gradient(180deg, #050A18 0%, #0A0E20 60%, #050A18 100%)
      `
    }}
  >
```

### 3.2 Migrar ActionButton → shadcn Button

```tsx
// ANTES (código crudo)
<button className="bg-blue-600 hover:bg-blue-700 text-white px-4 py-2 rounded-lg">
  Calcular
</button>

// DESPUÉS (shadcn Button PROMETEO)
import { Button } from '@/components/ui/button'
<Button variant="default">Calcular</Button>
```

### 3.3 Migrar PremiumCard → Card con variantes

```tsx
// ANTES
<div className="bg-gray-900 border border-gray-800 rounded-xl p-6">

// DESPUÉS
import { Card, CardContent } from '@/components/ui/card'
<Card className="bg-forge border-steel/50 rounded-2xl">
  <CardContent className="p-6">
```

### 3.4 PageMotion — Envolver todas las páginas

```tsx
// Crear src/components/layout/PageMotion.tsx (ver 08-animations.md)
// Envolver cada página:

// FlexionPage.tsx
export default function FlexionPage() {
  return (
    <PageMotion>
      {/* contenido existente */}
    </PageMotion>
  )
}
```

### 3.5 Animar MetricCards

Ver `08-animations.md` — sección "MetricCard animada".
Envolver las grids de resultados con `staggerContainer` + `staggerItem`.

---

## Fase 4 — Landing page (si aplica)

Si existe o se crea una landing page pública:

```tsx
// Secciones mínimas:
// 1. Hero — texto grande con gradiente + CTA
// 2. Features — 3 cards con iconos y gradientes sutiles
// 3. Social proof — "Usada por X ingenieros colombianos"
// 4. CTA final — botón fire + tagline

// Hero example:
<section className="min-h-screen flex items-center justify-center bg-prometeo-hero">
  <div className="max-w-4xl mx-auto text-center px-6">
    <motion.h1
      variants={fadeUp}
      initial="hidden"
      animate="visible"
      className="font-display text-7xl font-bold leading-none tracking-tight"
    >
      <span className="text-pure">El fuego del</span>{' '}
      <span className="bg-gradient-to-r from-ember via-ember-400 to-gold
                       bg-clip-text text-transparent">
        conocimiento estructural
      </span>
    </motion.h1>

    <motion.p
      variants={fadeUp}
      initial="hidden"
      animate="visible"
      transition={{ delay: 0.2 }}
      className="mt-6 text-xl text-muted font-sans max-w-2xl mx-auto"
    >
      Diseño estructural NSR-10 / ACI 318-19 con trazabilidad completa.
      Importa ETABS, verifica automáticamente y genera documentación.
    </motion.p>

    <motion.div
      variants={fadeUp}
      initial="hidden"
      animate="visible"
      transition={{ delay: 0.4 }}
      className="mt-10 flex items-center justify-center gap-4"
    >
      <Button size="xl" className="bg-gradient-fire shadow-lg shadow-ember-900/40">
        Comenzar gratis
      </Button>
      <Button variant="outline" size="xl">
        Ver demo
      </Button>
    </motion.div>
  </div>
</section>
```

---

## Checklist de implementación

### Fase 1 — Fundamentos
- [ ] Instalar shadcn/ui con `npx shadcn@latest init`
- [ ] Agregar 15 componentes shadcn básicos
- [ ] Instalar Framer Motion
- [ ] Actualizar fuentes en index.html
- [ ] Actualizar tailwind.config.ts con colores PROMETEO
- [ ] Reemplazar variables CSS en index.css
- [ ] Crear `src/lib/motion.ts`
- [ ] Instalar `tailwindcss-animate`

### Fase 2 — Identidad
- [ ] Cambiar title en index.html
- [ ] Actualizar logo en Sidebar y Topbar
- [ ] Cambiar "APP_ESTRUCTURAS" → "PROMETEO" en todo el código
- [ ] Actualizar package.json name

### Fase 3 — Componentes
- [ ] Migrar ActionButton → Button (shadcn)
- [ ] Migrar PremiumCard → Card (shadcn) + variantes
- [ ] Migrar SkeletonBlock/Proyecto/Viga → Skeleton (shadcn)
- [ ] Migrar StatusBadge → Badge (shadcn)
- [ ] Migrar BuscadorGlobal → Command (shadcn ⌘K)
- [ ] Migrar ConfirmacionDestructiva → Dialog (shadcn)
- [ ] Migrar TooltipAyuda → Tooltip (shadcn)
- [ ] Envolver todas las páginas con PageMotion
- [ ] Animar grids de MetricCards con stagger
- [ ] Animar valores numéricos con AnimatedValue
- [ ] Animar badges de verificación

### Fase 4 — Pulido
- [ ] Agregar fondo hero (radial gradient) al AppShell
- [ ] Aplicar `.glow-ember` a botones primarios activos
- [ ] Aplicar `border-gradient-fire` a cards de resultado activo
- [ ] Verificar todos los inputs tienen estilo forge/anvil
- [ ] Probar dark mode completo
- [ ] Verificar WCAG 2.1 AA en los colores principales
- [ ] Verificar `prefers-reduced-motion` en animaciones

---

## Archivos a crear

```
frontend/src/
├── lib/
│   └── motion.ts              ← variantes de animación
├── components/
│   └── layout/
│       └── PageMotion.tsx     ← wrapper de animación de página
```

---

## Tiempo estimado total

| Fase | Tiempo |
|------|--------|
| Fase 1 — Fundamentos | 1-2 días |
| Fase 2 — Renombramiento | 2-3 horas |
| Fase 3 — Componentes (parcial: prioridad 1+2) | 3-5 días |
| Fase 4 — Pulido | 1-2 días |
| **Total** | **~8-12 días de trabajo** |

> Recomendación: implementar en una rama `feature/prometeo-redesign`
> y hacer deploy a Vercel preview antes de mergear a main.
