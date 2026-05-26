# 08 · Animaciones — PROMETEO
## Framer Motion v11

Las animaciones de PROMETEO siguen una filosofía única:
**el fuego de Prometeo no aparece de golpe — surge, crece y domina.**
Cada animación refuerza la sensación de poder controlado y precisión técnica.

---

## Filosofía de movimiento

```
SUAVE → FIRME → PRECISO

Las animaciones comienzan lentas (como el fuego encendiéndose),
alcanzan su punto de mayor intensidad a la mitad,
y terminan con precisión matemática.
```

### Los tres tipos de movimiento en PROMETEO

**1. EMERGE** — Elementos que aparecen (fade + slide + scale)
Para: cards, resultados de cálculo, páginas entrantes

**2. FORJA** — Transformaciones de estado (color, escala, posición)
Para: botones hover, verificaciones que cambian estado, progress bars

**3. FLUYE** — Transiciones de navegación (page transitions)
Para: cambios de módulo, navegación entre vigas

---

## Instalación

```bash
npm install framer-motion
```

---

## Curvas de easing personalizadas

```ts
// src/lib/motion.ts — Constantes de animación PROMETEO

export const ease = {
  // Curva principal — surge suave, termina firme
  ember:   [0.25, 0.1, 0.25, 1.0],
  // Para elementos que caen (gravity)
  gravity: [0.34, 1.56, 0.64, 1],
  // Para estados hover (rápido y snappy)
  snap:    [0.4, 0, 0.2, 1],
  // Para page transitions (cinematográfico)
  cinematic: [0.76, 0, 0.24, 1],
  // Spring (para elementos físicos)
  spring: { type: "spring", stiffness: 300, damping: 30 },
  springLight: { type: "spring", stiffness: 200, damping: 20 },
}

export const duration = {
  instant:  0.1,
  fast:     0.15,
  normal:   0.25,
  slow:     0.4,
  dramatic: 0.6,
  cinematic: 0.8,
}
```

---

## Variantes de animación reutilizables

```ts
// src/lib/motion.ts — Variantes

// Fade + slide desde abajo (el más usado)
export const fadeUp = {
  hidden:  { opacity: 0, y: 20 },
  visible: { opacity: 1, y: 0, transition: { duration: 0.4, ease: ease.ember } },
  exit:    { opacity: 0, y: -10, transition: { duration: 0.2 } },
}

// Fade simple
export const fadeIn = {
  hidden:  { opacity: 0 },
  visible: { opacity: 1, transition: { duration: 0.3 } },
  exit:    { opacity: 0, transition: { duration: 0.15 } },
}

// Scale desde centro (para modales, cards premium)
export const scaleIn = {
  hidden:  { opacity: 0, scale: 0.95 },
  visible: { opacity: 1, scale: 1, transition: { duration: 0.3, ease: ease.snap } },
  exit:    { opacity: 0, scale: 0.97, transition: { duration: 0.2 } },
}

// Slide desde la derecha (navegación lateral)
export const slideRight = {
  hidden:  { opacity: 0, x: 30 },
  visible: { opacity: 1, x: 0, transition: { duration: 0.35, ease: ease.cinematic } },
  exit:    { opacity: 0, x: -20, transition: { duration: 0.2 } },
}

// Para listas (stagger)
export const staggerContainer = {
  hidden:  { opacity: 0 },
  visible: {
    opacity: 1,
    transition: { staggerChildren: 0.07, delayChildren: 0.1 },
  },
}

// Item de lista individual
export const staggerItem = {
  hidden:  { opacity: 0, y: 16 },
  visible: { opacity: 1, y: 0, transition: { duration: 0.35, ease: ease.ember } },
}

// Para números que cambian (counter animation)
export const numberReveal = {
  hidden:  { opacity: 0, y: 10, filter: "blur(4px)" },
  visible: { opacity: 1, y: 0, filter: "blur(0px)", transition: { duration: 0.4, ease: ease.ember } },
}

// Para verificaciones (cumple/no_cumple)
export const verificationReveal = {
  hidden:  { opacity: 0, scale: 0.8, rotate: -5 },
  visible: { opacity: 1, scale: 1, rotate: 0, transition: { ...ease.spring } },
}
```

---

## Componentes con animación

### Page Wrapper — Animación de entrada de página

```tsx
// src/components/layout/PageMotion.tsx
import { motion } from 'framer-motion'
import { slideRight } from '@/lib/motion'

export function PageMotion({ children }: { children: React.ReactNode }) {
  return (
    <motion.div
      variants={slideRight}
      initial="hidden"
      animate="visible"
      exit="exit"
      className="h-full"
    >
      {children}
    </motion.div>
  )
}
```

### MetricCard animada — Aparición en stagger

```tsx
// En la lista de resultados
import { motion } from 'framer-motion'
import { staggerContainer, staggerItem } from '@/lib/motion'

function ResultadosGrid({ resultados }: { resultados: Resultado[] }) {
  return (
    <motion.div
      variants={staggerContainer}
      initial="hidden"
      animate="visible"
      className="grid grid-cols-2 md:grid-cols-4 gap-4"
    >
      {resultados.map((r) => (
        <motion.div key={r.id} variants={staggerItem}>
          <MetricCard {...r} />
        </motion.div>
      ))}
    </motion.div>
  )
}
```

### Número animado — Para valores de resultado

```tsx
// Animar el número cuando cambia
import { motion, AnimatePresence } from 'framer-motion'
import { numberReveal } from '@/lib/motion'

function AnimatedValue({ value, unit }: { value: string; unit: string }) {
  return (
    <div className="flex items-baseline gap-2">
      <AnimatePresence mode="wait">
        <motion.span
          key={value}
          variants={numberReveal}
          initial="hidden"
          animate="visible"
          exit="hidden"
          className="font-mono text-3xl font-medium text-pure"
        >
          {value}
        </motion.span>
      </AnimatePresence>
      <span className="font-mono text-sm text-muted">{unit}</span>
    </div>
  )
}
```

### Badge de verificación animado

```tsx
import { motion } from 'framer-motion'
import { verificationReveal } from '@/lib/motion'

function VerificationBadgeAnimated({ estado }: { estado: EstadoVerificacion }) {
  return (
    <AnimatePresence mode="wait">
      <motion.span
        key={estado}
        variants={verificationReveal}
        initial="hidden"
        animate="visible"
        className={cn("badge", badgeClasses[estado])}
      >
        {labels[estado]}
      </motion.span>
    </AnimatePresence>
  )
}
```

### Progress bar de cálculo (con spring)

```tsx
function CalculoProgress({ progreso }: { progreso: number }) {
  return (
    <div className="h-1.5 bg-steel rounded-full overflow-hidden">
      <motion.div
        className="h-full bg-gradient-to-r from-ember to-gold rounded-full"
        initial={{ width: "0%" }}
        animate={{ width: `${progreso}%` }}
        transition={{ type: "spring", stiffness: 100, damping: 20 }}
      />
    </div>
  )
}
```

### Hover card — Elevación interactiva

```tsx
function HoverCard({ children, className }: CardProps) {
  return (
    <motion.div
      whileHover={{ y: -4, scale: 1.01 }}
      whileTap={{ scale: 0.99 }}
      transition={{ duration: 0.2, ease: [0.4, 0, 0.2, 1] }}
      className={cn("bg-forge border border-steel/50 rounded-2xl", className)}
    >
      {children}
    </motion.div>
  )
}
```

### Sidebar navigation — Item activo

```tsx
function NavItem({ icon, label, active, onClick }: NavItemProps) {
  return (
    <motion.button
      onClick={onClick}
      className="relative w-full flex items-center gap-3 px-3 py-2.5 rounded-xl"
      whileHover={{ x: 2 }}
      whileTap={{ scale: 0.98 }}
    >
      {active && (
        <motion.div
          layoutId="activeNav"
          className="absolute inset-0 bg-ember/10 border border-ember/20 rounded-xl"
          transition={{ type: "spring", stiffness: 400, damping: 35 }}
        />
      )}
      <span className={cn("relative z-10", active ? "text-ember" : "text-muted")}>
        {icon}
      </span>
      <span className={cn("relative z-10 text-sm font-medium font-sans",
        active ? "text-pure" : "text-muted"
      )}>
        {label}
      </span>
    </motion.button>
  )
}
```

### Modal con AnimatePresence

```tsx
import { AnimatePresence, motion } from 'framer-motion'

function PrometeoModal({ open, onClose, children }: ModalProps) {
  return (
    <AnimatePresence>
      {open && (
        <>
          <motion.div
            key="overlay"
            initial={{ opacity: 0 }}
            animate={{ opacity: 1 }}
            exit={{ opacity: 0 }}
            transition={{ duration: 0.2 }}
            className="fixed inset-0 bg-midnight/80 backdrop-blur-sm z-40"
            onClick={onClose}
          />
          <motion.div
            key="modal"
            variants={scaleIn}
            initial="hidden"
            animate="visible"
            exit="exit"
            className="fixed inset-x-4 top-[10%] md:inset-auto md:left-1/2 md:-translate-x-1/2
                       md:w-full md:max-w-lg bg-forge border border-steel/50
                       rounded-2xl shadow-2xl z-50 p-6"
          >
            {children}
          </motion.div>
        </>
      )}
    </AnimatePresence>
  )
}
```

---

## Page Transitions con React Router

```tsx
// src/main.tsx o src/App.tsx
import { AnimatePresence } from 'framer-motion'
import { useLocation } from 'react-router-dom'

function AnimatedRoutes() {
  const location = useLocation()

  return (
    <AnimatePresence mode="wait" initial={false}>
      <Routes location={location} key={location.pathname}>
        {/* tus rutas */}
      </Routes>
    </AnimatePresence>
  )
}
```

---

## Reglas de animación

### ✅ Siempre
- Animar entrada de resultados de cálculo (el usuario espera, merece una respuesta visual)
- Usar `AnimatePresence` para elementos que salen del DOM
- `layoutId` para transiciones de elementos compartidos (nav activo, tabs)
- Reducir animaciones si el usuario prefiere `prefers-reduced-motion`

### ❌ Nunca
- Animaciones de más de 0.8s (se sienten lentas)
- Animar scroll o posición de página (mareo)
- Usar `bounce` en contexto técnico (rompe la seriedad)
- Animaciones en tablas de datos con muchas filas (solo animar la primera vez)

### Respeto a `prefers-reduced-motion`

```tsx
// src/hooks/useReducedMotion.ts
import { useReducedMotion as useFramerReducedMotion } from 'framer-motion'

export function useMotionSafe() {
  const shouldReduce = useFramerReducedMotion()
  return {
    transition: shouldReduce ? { duration: 0 } : undefined,
    animate: shouldReduce ? {} : undefined,
  }
}
```
