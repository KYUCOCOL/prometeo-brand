# 09 · Gradientes — PROMETEO

Los gradientes de PROMETEO son la firma visual más inmediata de la marca.
No son decoración — son la manifestación visual del fuego de Prometeo.

---

## Filosofía de gradientes

```
OSCURIDAD CÓSMICA  →  FUEGO  →  LUZ DIVINA

Cada gradiente cuenta una historia:
el fondo oscuro del cosmos griego,
el fuego que Prometeo robó,
la luz del conocimiento compartido.
```

---

## Gradientes principales

### 1. HERO — El cosmos de PROMETEO

El fondo principal de la aplicación y landing page.
Oscuro, profundo, con un toque de vida azul-púrpura en las esquinas.

```css
/* Hero background — el universo antes del fuego */
background: radial-gradient(
  ellipse 80% 60% at 50% -20%,
  rgba(124, 58, 237, 0.15) 0%,      /* divine arriba */
  transparent 60%
),
radial-gradient(
  ellipse 60% 40% at 80% 80%,
  rgba(59, 130, 246, 0.08) 0%,      /* celestial esquina */
  transparent 50%
),
linear-gradient(
  180deg,
  #050A18 0%,
  #0A0E20 50%,
  #050A18 100%
);
```

**Clase Tailwind custom:**
```css
.bg-hero {
  background: var(--gradient-hero);
  position: relative;
}

.bg-hero::before {
  content: '';
  position: absolute;
  inset: 0;
  background: radial-gradient(ellipse 80% 60% at 50% -20%,
    rgba(124, 58, 237, 0.12), transparent 60%);
  pointer-events: none;
}
```

---

### 2. FIRE — El fuego de Prometeo

Para botones primarios, barras de progreso, acentos de acción.

```css
/* Fire gradient — el fuego robado */
--gradient-fire: linear-gradient(135deg, #C2410C 0%, #EA580C 40%, #F97316 100%);

/* Fire glow — con brillo de fuego */
--gradient-fire-glow: linear-gradient(135deg, #EA580C, #F97316);
box-shadow: 0 0 30px rgba(234, 88, 12, 0.3);

/* Fire subtle — para fondos de sección activa */
background: linear-gradient(135deg,
  rgba(234, 88, 12, 0.08) 0%,
  rgba(249, 115, 22, 0.04) 100%
);
```

---

### 3. DIVINE — La luz del conocimiento

Para elementos premium, gradientes de hero text, badges especiales.

```css
/* Divine gradient — de Prometeo a los dioses */
--gradient-divine: linear-gradient(135deg, #7C3AED 0%, #3B82F6 100%);

/* Aurora — el gradiente más dramático */
--gradient-aurora: linear-gradient(
  135deg,
  #EA580C  0%,
  #7C3AED  50%,
  #3B82F6  100%
);

/* Divine subtle — para cards premium */
background: linear-gradient(
  135deg,
  rgba(124, 58, 237, 0.12) 0%,
  rgba(59, 130, 246, 0.08) 100%
);
border: 1px solid rgba(124, 58, 237, 0.2);
```

---

### 4. COSMIC — Cards y paneles

El gradiente de las cards y superficies de la UI.

```css
/* Cosmic card — superficie elevada */
--gradient-cosmic: linear-gradient(
  145deg,
  #1A2540 0%,
  #0D1526 100%
);

/* Cosmic hover — cuando el cursor está encima */
--gradient-cosmic-hover: linear-gradient(
  145deg,
  #1E2D4A 0%,
  #1A2540 100%
);
```

---

### 5. GOLD — Premio y logro

Para badges premium, indicadores de éxito mayor, exportación exitosa.

```css
/* Gold gradient — el trofeo de Prometeo */
--gradient-gold: linear-gradient(135deg, #B45309 0%, #D97706 40%, #F59E0B 100%);

/* Gold text — para texto dorado en hero */
background: linear-gradient(135deg, #F59E0B, #FBBF24);
-webkit-background-clip: text;
-webkit-text-fill-color: transparent;
```

---

### 6. STATUS — Verificaciones estructurales

```css
/* Cumple — éxito estructural */
background: linear-gradient(135deg,
  rgba(16, 185, 129, 0.12) 0%,
  rgba(16, 185, 129, 0.04) 100%
);
border: 1px solid rgba(16, 185, 129, 0.2);

/* Revisar — precaución */
background: linear-gradient(135deg,
  rgba(245, 158, 11, 0.12) 0%,
  rgba(245, 158, 11, 0.04) 100%
);
border: 1px solid rgba(245, 158, 11, 0.2);

/* No cumple — falla */
background: linear-gradient(135deg,
  rgba(239, 68, 68, 0.12) 0%,
  rgba(239, 68, 68, 0.04) 100%
);
border: 1px solid rgba(239, 68, 68, 0.2);
```

---

## Gradientes de texto (Text Gradient)

Solo usar en títulos de display (mínimo 28px).

```tsx
// Texto fuego — para hero y headings principales
<h1 className="bg-gradient-to-r from-ember via-ember-400 to-gold
               bg-clip-text text-transparent
               font-display text-6xl font-bold">
  PROMETEO
</h1>

// Texto divine — para features premium
<h2 className="bg-gradient-to-r from-divine to-celestial
               bg-clip-text text-transparent
               font-display text-3xl font-semibold">
  Análisis Sísmico Completo
</h2>

// Texto aurora — el más dramático, usar con moderación
<span className="bg-gradient-to-r from-ember via-divine to-celestial
                 bg-clip-text text-transparent">
  NSR-10 / ACI 318-19
</span>
```

---

## Extensión Tailwind — Clases custom

```js
// tailwind.config.ts
backgroundImage: {
  'gradient-hero':    'linear-gradient(180deg, #050A18 0%, #0A0E20 50%, #050A18 100%)',
  'gradient-fire':    'linear-gradient(135deg, #C2410C 0%, #EA580C 40%, #F97316 100%)',
  'gradient-divine':  'linear-gradient(135deg, #7C3AED 0%, #3B82F6 100%)',
  'gradient-cosmic':  'linear-gradient(145deg, #1A2540 0%, #0D1526 100%)',
  'gradient-gold':    'linear-gradient(135deg, #B45309 0%, #F59E0B 100%)',
  'gradient-aurora':  'linear-gradient(135deg, #EA580C 0%, #7C3AED 50%, #3B82F6 100%)',
  'gradient-success': 'linear-gradient(135deg, rgba(16,185,129,0.12), rgba(16,185,129,0.04))',
  'gradient-warning': 'linear-gradient(135deg, rgba(245,158,11,0.12), rgba(245,158,11,0.04))',
  'gradient-error':   'linear-gradient(135deg, rgba(239,68,68,0.12), rgba(239,68,68,0.04))',
},
```

---

## CSS Global — Clases utilitarias

```css
/* ============================================================
   src/index.css — Gradientes PROMETEO
   ============================================================ */

/* Fondo hero con noise texture sutil */
.bg-prometeo-hero {
  background:
    url("data:image/svg+xml,%3Csvg viewBox='0 0 200 200' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='n'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.9' numOctaves='4' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23n)' opacity='0.03'/%3E%3C/svg%3E"),
    radial-gradient(ellipse 80% 60% at 50% -20%, rgba(124,58,237,0.12), transparent 60%),
    linear-gradient(180deg, #050A18 0%, #0A0E20 60%, #050A18 100%);
}

/* Gradiente de fuego animado — para loading states */
@keyframes fireShimmer {
  0%   { background-position: 0% 50%; }
  50%  { background-position: 100% 50%; }
  100% { background-position: 0% 50%; }
}

.bg-fire-animated {
  background: linear-gradient(270deg, #C2410C, #EA580C, #F97316, #FBBF24);
  background-size: 400% 400%;
  animation: fireShimmer 3s ease infinite;
}

/* Skeleton shimmer */
@keyframes shimmer {
  0%   { background-position: -200% 0; }
  100% { background-position: 200% 0; }
}

.skeleton-shimmer {
  background: linear-gradient(
    90deg,
    #1A2540 25%,
    #243352 50%,
    #1A2540 75%
  );
  background-size: 200% 100%;
  animation: shimmer 1.5s ease-in-out infinite;
}

/* Glow effects */
.glow-ember {
  box-shadow: 0 0 20px rgba(234, 88, 12, 0.25),
              0 0 60px rgba(234, 88, 12, 0.1);
}

.glow-divine {
  box-shadow: 0 0 20px rgba(124, 58, 237, 0.25),
              0 0 60px rgba(124, 58, 237, 0.1);
}

.glow-celestial {
  box-shadow: 0 0 20px rgba(59, 130, 246, 0.25),
              0 0 60px rgba(59, 130, 246, 0.1);
}

/* Border gradient */
.border-gradient-fire {
  border: 1px solid transparent;
  background:
    linear-gradient(#1A2540, #1A2540) padding-box,
    linear-gradient(135deg, #EA580C, #F97316) border-box;
}

.border-gradient-divine {
  border: 1px solid transparent;
  background:
    linear-gradient(#1A2540, #1A2540) padding-box,
    linear-gradient(135deg, #7C3AED, #3B82F6) border-box;
}
```

---

## Uso correcto de gradientes

### ✅ Usar
- Hero background: `bg-prometeo-hero` — en toda la app de fondo
- Cards elevadas: `bg-gradient-cosmic`
- Botón primario: `bg-gradient-fire`
- Texto hero: `bg-gradient-to-r from-ember to-gold bg-clip-text`
- Progreso: `bg-gradient-fire` en el relleno
- Bordes especiales: `border-gradient-fire` o `border-gradient-divine`
- Glow en elementos activos: `.glow-ember`

### ❌ No usar
- Gradientes en texto menor a 24px
- Más de 2 gradientes en el mismo viewport visible
- Aurora gradient en más de 1 elemento por página
- Gradiente de texto + glow en el mismo elemento (demasiado)
- Backgrounds blancos o de colores planos brillantes (rompe el dark theme)
