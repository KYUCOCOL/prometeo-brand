# 07 · Sistema de Componentes — PROMETEO
## shadcn/ui + Radix UI Primitives

En lugar de código Tailwind crudo, PROMETEO adopta **shadcn/ui** como base del sistema de diseño.
shadcn/ui no es una dependencia — son componentes que viven en tu codebase,
totalmente customizables, accesibles (Radix) y perfectamente integrados con Tailwind.

---

## ¿Por qué shadcn/ui?

| Criterio | shadcn/ui | Código Tailwind crudo |
|----------|-----------|----------------------|
| **Accesibilidad** | ✅ Radix UI (ARIA, keyboard nav) | ❌ Manual |
| **Customización** | ✅ Total (tus archivos) | ✅ Total |
| **Consistencia** | ✅ Sistema unificado | ⚠️ Depende del dev |
| **Mantenibilidad** | ✅ Componentes nombrados | ❌ Clases repetidas |
| **Bundle size** | ✅ Solo lo que uses | ✅ Solo lo que uses |
| **Animaciones** | ✅ Integrado con Framer Motion | ❌ Manual |
| **Dark mode** | ✅ CSS variables nativas | ⚠️ Manual |
| **Forms** | ✅ React Hook Form integration | ❌ Manual |

---

## Instalación

```bash
# En frontend/
npx shadcn@latest init

# Cuando pregunte, elegir:
# ✓ Style: New York (más refinado)
# ✓ Base color: Slate → después lo personalizamos
# ✓ CSS variables: Yes
# ✓ Tailwind config: tailwind.config.ts
# ✓ Components dir: src/components/ui

# Agregar componentes uno a uno:
npx shadcn@latest add button
npx shadcn@latest add card
npx shadcn@latest add dialog
npx shadcn@latest add input
npx shadcn@latest add label
npx shadcn@latest add select
npx shadcn@latest add table
npx shadcn@latest add badge
npx shadcn@latest add toast
npx shadcn@latest add tooltip
npx shadcn@latest add separator
npx shadcn@latest add tabs
npx shadcn@latest add sheet
npx shadcn@latest add dropdown-menu
npx shadcn@latest add command
npx shadcn@latest add popover
npx shadcn@latest add skeleton
npx shadcn@latest add progress
npx shadcn@latest add alert
npx shadcn@latest add avatar
```

---

## Configuración de variables CSS — PROMETEO Theme

Reemplazar el contenido de `src/index.css` (sección `:root` y `.dark`):

```css
@layer base {
  :root {
    /* PROMETEO Dark — valores HSL para shadcn */
    --background:       222 67% 6%;      /* #050A18 Midnight */
    --foreground:       210 20% 98%;     /* #F9FAFB Pure */

    --card:             220 60% 10%;     /* #0D1526 Abyss */
    --card-foreground:  210 20% 98%;

    --popover:          218 50% 18%;     /* #1A2540 Forge */
    --popover-foreground: 210 20% 98%;

    --primary:          21 90% 48%;      /* #EA580C Ember */
    --primary-foreground: 0 0% 100%;

    --secondary:        218 44% 21%;     /* #1E2D4A Anvil */
    --secondary-foreground: 210 20% 98%;

    --muted:            218 40% 23%;     /* #243352 Steel */
    --muted-foreground: 218 11% 65%;     /* #9CA3AF */

    --accent:           217 91% 60%;     /* #3B82F6 Celestial */
    --accent-foreground: 0 0% 100%;

    --destructive:      0 84% 60%;       /* #EF4444 */
    --destructive-foreground: 0 0% 100%;

    --border:           218 40% 23%;     /* #243352 Steel */
    --input:            218 44% 21%;     /* #1E2D4A */
    --ring:             21 90% 48%;      /* #EA580C — focus ring */

    --radius: 0.625rem;                  /* 10px — redondeado premium */
  }
}
```

---

## Componentes prioritarios para PROMETEO

### 1. Button — Variantes customizadas

```tsx
// src/components/ui/button.tsx — Agregar variantes PROMETEO
const buttonVariants = cva(
  "inline-flex items-center justify-center gap-2 whitespace-nowrap font-sans font-medium transition-all duration-200 focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-ember focus-visible:ring-offset-2 focus-visible:ring-offset-abyss disabled:pointer-events-none disabled:opacity-50",
  {
    variants: {
      variant: {
        // Primario: fuego
        default:   "bg-ember text-white hover:bg-ember-500 shadow-lg shadow-ember-900/40",
        // Secundario: acero
        secondary: "bg-forge border border-steel text-pure hover:bg-anvil",
        // Ghost
        ghost:     "text-muted hover:text-pure hover:bg-forge",
        // Destructivo
        destructive: "bg-red-900/20 border border-red-800 text-red-400 hover:bg-red-900/40",
        // Divine: para acciones premium
        divine:    "bg-gradient-to-r from-divine to-celestial text-white shadow-lg shadow-divine/30 hover:opacity-90",
        // Outline
        outline:   "border border-steel bg-transparent text-pure hover:bg-forge hover:border-ember/50",
        // Link
        link:      "text-celestial underline-offset-4 hover:underline",
      },
      size: {
        sm:   "h-8  px-3 text-xs rounded-md",
        md:   "h-9  px-4 text-sm rounded-lg",
        default: "h-10 px-5 text-sm rounded-lg",
        lg:   "h-11 px-6 text-base rounded-xl",
        xl:   "h-13 px-8 text-lg rounded-xl",
        icon: "h-9  w-9  rounded-lg",
      },
    },
    defaultVariants: { variant: "default", size: "default" },
  }
)
```

### 2. Card — Base de toda la UI

```tsx
// src/components/ui/card.tsx — Variantes PROMETEO
export function PrometeoCard({ children, className, variant = "default" }: CardProps) {
  const variants = {
    default: "bg-forge border border-steel/50 rounded-2xl",
    elevated: "bg-gradient-to-br from-forge to-abyss border border-steel/30 rounded-2xl shadow-xl shadow-midnight/50",
    ember: "bg-forge border border-ember/20 rounded-2xl shadow-lg shadow-ember/10",
    divine: "bg-gradient-to-br from-divine/10 to-celestial/10 border border-divine/20 rounded-2xl",
    glass: "backdrop-blur-md bg-white/5 border border-white/10 rounded-2xl",
  }
  return (
    <div className={cn(variants[variant], "p-6", className)}>
      {children}
    </div>
  )
}
```

### 3. Badge — Estados de verificación

```tsx
// Para estados NSR-10: cumple / revisar / no_cumple
const verificationBadgeVariants = {
  cumple:    "bg-emerald-900/30 border border-emerald-700/50 text-emerald-400",
  revisar:   "bg-amber-900/30 border border-amber-700/50 text-amber-400",
  no_cumple: "bg-red-900/30 border border-red-700/50 text-red-400",
  no_aplica: "bg-steel/50 border border-smoke/30 text-muted",
}

export function VerificationBadge({ estado }: { estado: EstadoVerificacion }) {
  const labels = { cumple: "Cumple", revisar: "Revisar", no_cumple: "No cumple", no_aplica: "N/A" }
  return (
    <span className={cn(
      "inline-flex items-center gap-1.5 px-2.5 py-1 rounded-full text-xs font-medium font-sans",
      verificationBadgeVariants[estado]
    )}>
      {estado === 'cumple' && <Check className="h-3 w-3" />}
      {estado === 'revisar' && <AlertTriangle className="h-3 w-3" />}
      {estado === 'no_cumple' && <X className="h-3 w-3" />}
      {labels[estado]}
    </span>
  )
}
```

### 4. Input — Campos de cálculo

```tsx
// Input para valores numéricos de ingeniería
export function EngineeringInput({ label, unit, norm, ...props }: EngineeringInputProps) {
  return (
    <div className="space-y-1.5">
      <label className="text-xs font-sans text-muted uppercase tracking-wider">{label}</label>
      <div className="relative">
        <Input
          className="font-mono bg-anvil border-steel text-pure pr-14
                     focus:border-ember/50 focus:ring-ember/20
                     placeholder:text-muted/50"
          {...props}
        />
        {unit && (
          <span className="absolute right-3 top-1/2 -translate-y-1/2
                           font-mono text-xs text-muted pointer-events-none">
            {unit}
          </span>
        )}
      </div>
      {norm && (
        <span className="text-2xs font-mono text-celestial/60">
          {norm}
        </span>
      )}
    </div>
  )
}
```

### 5. MetricCard — Valores de resultado

```tsx
export function MetricCard({ label, value, unit, status, norm }: MetricCardProps) {
  const statusColors = {
    cumple: "border-emerald-700/30 shadow-emerald-900/20",
    revisar: "border-amber-700/30 shadow-amber-900/20",
    no_cumple: "border-red-700/30 shadow-red-900/20",
    default: "border-steel/50",
  }

  return (
    <div className={cn(
      "bg-forge rounded-2xl p-5 border shadow-lg transition-all duration-300",
      "hover:translate-y-[-2px] hover:shadow-xl",
      statusColors[status ?? 'default']
    )}>
      <p className="text-xs font-sans text-muted uppercase tracking-wider mb-3">{label}</p>
      <div className="flex items-baseline gap-2">
        <span className="font-mono text-3xl font-medium text-pure">{value}</span>
        <span className="font-mono text-sm text-muted">{unit}</span>
      </div>
      {norm && (
        <p className="mt-2 font-mono text-2xs text-celestial/60">{norm}</p>
      )}
    </div>
  )
}
```

---

## Tabla de componentes por módulo

| Módulo | Componentes shadcn principales |
|--------|-------------------------------|
| Dashboard / Olimpo | Card, Badge, Separator, Table, Skeleton |
| Diseño de vigas | Input, Select, Tabs, Tooltip, Progress |
| Columnas | Dialog, Table, Badge, Popover |
| Zapatas | Card, Input, Alert |
| Sismicidad | Tabs, Progress, Card, Badge |
| Importación ETABS | Sheet (drawer), Table, Progress, Alert |
| Exportación PDF | Button (divine), Toast, Progress |
| Autenticación | Input, Button, Label, Alert |
| Buscador global | Command (⌘K) |
| Modales de confirmación | Dialog, Button (destructive) |

---

## Dependencias a instalar

```bash
cd frontend

# shadcn/ui
npx shadcn@latest init

# Framer Motion
npm install framer-motion

# Fuentes (si no están)
# Agregar en index.html (ver 03-typography.md)

# React Hook Form (ya incluido con shadcn)
npm install react-hook-form @hookform/resolvers zod

# Class variance authority (ya incluido)
npm install class-variance-authority clsx tailwind-merge
```

---

## Migración del código existente

### Prioridad 1 — Alta visibilidad
- [ ] `ActionButton.tsx` → usar `Button` de shadcn
- [ ] `PremiumCard.tsx` → usar `Card` de shadcn + custom variants
- [ ] `StatusBadge.tsx` + `VerificationBadge.tsx` → usar `Badge` de shadcn
- [ ] `SkeletonBlock.tsx` → usar `Skeleton` de shadcn

### Prioridad 2 — Flujo principal
- [ ] Todos los `<input>` crudos en FlexionPage, CortantePage → `EngineeringInput`
- [ ] Todos los `<select>` → `Select` de shadcn
- [ ] `ConfirmacionDestructiva.tsx` → `Dialog` de shadcn
- [ ] `BuscadorGlobal.tsx` → `Command` de shadcn (⌘K)

### Prioridad 3 — Nice to have
- [ ] `TooltipAyuda.tsx` → `Tooltip` de shadcn
- [ ] Notificaciones (sonner) → mantener, ya es moderno
- [ ] `ModalAyudaAtajos.tsx` → `Sheet` de shadcn (drawer)
