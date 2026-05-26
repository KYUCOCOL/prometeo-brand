# 02 · Paleta de Colores — PROMETEO

La paleta de PROMETEO nació del mito: **la oscuridad del cosmos** antes del fuego,
**el fuego mismo** que Prometeo roba, y **la luz divina** del conocimiento compartido.

---

## Filosofía cromática

```
OSCURIDAD CÓSMICA    →    FUEGO DE PROMETEO    →    LUZ DEL CONOCIMIENTO
(fondos profundos)         (acento primario)          (texto, detalles, éxito)
#050A18 · #0D1526          #EA580C · #F48C06           #F9FAFB · #F59E0B
```

---

## Paleta principal

### Fondos (Dark-first)

| Nombre | Hex | HSL | Uso |
|--------|-----|-----|-----|
| **Midnight** | `#050A18` | 222° 67% 6% | Fondo raíz (body, html) |
| **Abyss** | `#0D1526` | 220° 60% 10% | Fondo de páginas |
| **Void** | `#111827` | 221° 39% 11% | Alternativa de fondo |
| **Forge** | `#1A2540` | 218° 50% 18% | Cards, paneles |
| **Anvil** | `#1E2D4A` | 218° 44% 21% | Cards hover, sidebars |
| **Steel** | `#243352` | 218° 40% 23% | Bordes de componentes |
| **Smoke** | `#2D3D5C` | 218° 35% 28% | Separadores, dividers |

### Fuego — Acento Primario (Ember)

| Nombre | Hex | HSL | Uso |
|--------|-----|-----|-----|
| **Ember-950** | `#431407` | 15° 85% 15% | Hover sombras profundas |
| **Ember-900** | `#7C2D12` | 15° 80% 27% | Estados pressed |
| **Ember-700** | `#C2410C` | 15° 84% 40% | Botones secundarios |
| **Ember-600** | `#EA580C` | 21° 90% 48% | **Color primario principal** |
| **Ember-500** | `#F97316` | 25° 95% 53% | Hover de primario |
| **Ember-400** | `#FB923C` | 27° 96% 61% | Estados activos claros |
| **Ember-300** | `#FCA55D` | 28° 95% 68% | Bordes activos |
| **Ember-100** | `#FFEDD5` | 28° 100% 91% | Fondos de estado activo |

### Celestial — Acento Secundario (Electric Blue)

| Nombre | Hex | HSL | Uso |
|--------|-----|-----|-----|
| **Celestial-900** | `#1E3A8A` | 224° 63% 33% | Estados pressed |
| **Celestial-700** | `#1D4ED8` | 224° 76% 48% | Links, iconos informativos |
| **Celestial-600** | `#2563EB` | 221° 83% 53% | Variante secundaria |
| **Celestial-500** | `#3B82F6` | 217° 91% 60% | **Secondary principal** |
| **Celestial-400** | `#60A5FA` | 213° 94% 68% | Hover secondary |
| **Celestial-100** | `#DBEAFE` | 214° 95% 93% | Fondos info |

### Divine — Acento Terciario (Purple)

| Nombre | Hex | HSL | Uso |
|--------|-----|-----|-----|
| **Divine-900** | `#4C1D95` | 263° 70% 35% | Estados pressed |
| **Divine-700** | `#6D28D9` | 263° 69% 51% | Gradientes premium |
| **Divine-600** | `#7C3AED` | 258° 82% 57% | **Tertiary principal** |
| **Divine-500** | `#8B5CF6` | 258° 90% 66% | Hover tertiary |
| **Divine-300** | `#A78BFA` | 258° 93% 76% | Acentos suaves |
| **Divine-100** | `#EDE9FE` | 258° 100% 96% | Fondos premium |

### Gold — Premium / Dorado Mítico

| Nombre | Hex | HSL | Uso |
|--------|-----|-----|-----|
| **Gold-900** | `#78350F` | 33° 81% 26% | Sombras doradas |
| **Gold-600** | `#D97706` | 33° 92% 44% | Gold hover |
| **Gold-500** | `#F59E0B` | 38° 92% 50% | **Gold principal (premium)** |
| **Gold-400** | `#FBBF24` | 43° 96% 56% | Badges premium, crowns |
| **Gold-100** | `#FEF3C7` | 46° 100% 89% | Fondos premium suaves |

### Texto

| Nombre | Hex | Uso |
|--------|-----|-----|
| **Pure** | `#F9FAFB` | Texto principal en dark |
| **Bright** | `#F3F4F6` | Texto secundario en dark |
| **Muted** | `#9CA3AF` | Texto deshabilitado / placeholder |
| **Faint** | `#6B7280` | Texto de ayuda, metadata |

### Estados semánticos

| Estado | Color | Hex | Uso |
|--------|-------|-----|-----|
| **Éxito** | Emerald | `#10B981` | Verificaciones cumple, guardado |
| **Éxito hover** | Emerald | `#059669` | Hover en verde |
| **Warning** | Amber | `#F59E0B` | Estados "revisar", advertencias |
| **Error** | Red | `#EF4444` | Verificaciones no_cumple, errores |
| **Error hover** | Red | `#DC2626` | Hover en rojo |
| **Info** | Blue | `#3B82F6` | Información, tooltips |

---

## CSS Custom Properties

```css
/* ============================================
   PROMETEO Design System — CSS Variables
   ============================================ */
:root {
  /* Fondos */
  --color-midnight:    #050A18;
  --color-abyss:       #0D1526;
  --color-forge:       #1A2540;
  --color-anvil:       #1E2D4A;
  --color-steel:       #243352;
  --color-smoke:       #2D3D5C;

  /* Fuego — Primary */
  --color-ember-950:   #431407;
  --color-ember-900:   #7C2D12;
  --color-ember-700:   #C2410C;
  --color-ember:       #EA580C;       /* PRIMARY */
  --color-ember-500:   #F97316;
  --color-ember-400:   #FB923C;
  --color-ember-100:   #FFEDD5;

  /* Celestial — Secondary */
  --color-celestial-900: #1E3A8A;
  --color-celestial:     #3B82F6;     /* SECONDARY */
  --color-celestial-400: #60A5FA;
  --color-celestial-100: #DBEAFE;

  /* Divine — Tertiary */
  --color-divine-900:  #4C1D95;
  --color-divine:      #7C3AED;       /* TERTIARY */
  --color-divine-300:  #A78BFA;
  --color-divine-100:  #EDE9FE;

  /* Gold — Premium */
  --color-gold:        #F59E0B;       /* PREMIUM */
  --color-gold-400:    #FBBF24;
  --color-gold-100:    #FEF3C7;

  /* Texto */
  --color-text-primary:   #F9FAFB;
  --color-text-secondary: #9CA3AF;
  --color-text-muted:     #6B7280;

  /* Estados */
  --color-success:  #10B981;
  --color-warning:  #F59E0B;
  --color-error:    #EF4444;
  --color-info:     #3B82F6;

  /* Gradientes principales */
  --gradient-hero:    linear-gradient(135deg, #050A18 0%, #0D0E2B 50%, #0A1628 100%);
  --gradient-fire:    linear-gradient(135deg, #EA580C 0%, #F97316 100%);
  --gradient-divine:  linear-gradient(135deg, #7C3AED 0%, #3B82F6 100%);
  --gradient-cosmic:  linear-gradient(135deg, #1A2540 0%, #0D1526 100%);
  --gradient-gold:    linear-gradient(135deg, #D97706 0%, #F59E0B 100%);
  --gradient-aurora:  linear-gradient(135deg, #EA580C 0%, #7C3AED 50%, #3B82F6 100%);
}
```

---

## Extensión de Tailwind

```js
// tailwind.config.ts — Colores PROMETEO
colors: {
  midnight: '#050A18',
  abyss:    '#0D1526',
  forge:    '#1A2540',
  anvil:    '#1E2D4A',
  steel:    '#243352',
  smoke:    '#2D3D5C',

  ember: {
    950: '#431407',
    900: '#7C2D12',
    700: '#C2410C',
    DEFAULT: '#EA580C',
    500: '#F97316',
    400: '#FB923C',
    100: '#FFEDD5',
  },
  celestial: {
    900: '#1E3A8A',
    DEFAULT: '#3B82F6',
    400: '#60A5FA',
    100: '#DBEAFE',
  },
  divine: {
    900: '#4C1D95',
    DEFAULT: '#7C3AED',
    300: '#A78BFA',
    100: '#EDE9FE',
  },
  gold: {
    DEFAULT: '#F59E0B',
    400: '#FBBF24',
    100: '#FEF3C7',
  },
},
```

---

## Uso en contexto

### ¿Cuándo usar cada color?

**Ember (fuego) — Primary**
- Botón de acción principal (CTA)
- Iconos de acción primaria
- Indicadores de progreso activo
- Hover states en navegación
- Bordes de inputs enfocados

**Celestial (azul) — Secondary**
- Links y acciones secundarias
- Badges informativos
- Iconos de ayuda y tooltips
- Acciones de navegación
- Historial, logs, trazabilidad

**Divine (púrpura) — Tertiary**
- Premium features
- Gradientes de hero sections
- Badges especiales (beta, nuevo)
- Fondos de modales importantes

**Gold — Premium**
- Badges "Pro" / "Premium"
- Indicadores de ownership
- Elementos de celebración (éxito en export)
- Coronas y trofeos de usuario

**Emerald — Éxito**
- Verificaciones "cumple"
- Estado "guardado"
- Checkmarks en steps completados
- Indicadores de sistema saludable

**Red — Error**
- Verificaciones "no cumple"
- Errores de validación
- Alertas críticas
- Estados destructivos

---

## Paleta en contexto visual

```
PROMETEO Dark UI — Ejemplo de capas

┌─────────────────────────────────────────────────┐
│  #050A18  ← Fondo raíz (Midnight)               │
│  ┌───────────────────────────────────────────┐  │
│  │  #0D1526  ← Fondo de página (Abyss)       │  │
│  │  ┌─────────────────────────────────────┐  │  │
│  │  │  #1A2540  ← Card (Forge)            │  │  │
│  │  │  ┌───────────────────────────────┐  │  │  │
│  │  │  │  #1E2D4A  ← Card hover (Anvil)│  │  │  │
│  │  │  │  Texto: #F9FAFB (Pure)        │  │  │  │
│  │  │  │  Sub-texto: #9CA3AF (Muted)   │  │  │  │
│  │  │  │  Border: #243352 (Steel)      │  │  │  │
│  │  │  │  Accent: #EA580C (Ember)  🔥  │  │  │  │
│  │  │  └───────────────────────────────┘  │  │  │
│  │  └─────────────────────────────────────┘  │  │
│  └───────────────────────────────────────────┘  │
└─────────────────────────────────────────────────┘
```

---

## Reglas de accesibilidad (WCAG 2.1 AA)

| Texto sobre fondo | Contraste | Cumple AA |
|-------------------|-----------|-----------|
| `#F9FAFB` sobre `#050A18` | 19.8 : 1 | ✅ AAA |
| `#F9FAFB` sobre `#0D1526` | 16.2 : 1 | ✅ AAA |
| `#F9FAFB` sobre `#1A2540` | 11.4 : 1 | ✅ AAA |
| `#EA580C` sobre `#0D1526` | 4.7 : 1  | ✅ AA  |
| `#F97316` sobre `#0D1526` | 6.1 : 1  | ✅ AA  |
| `#9CA3AF` sobre `#0D1526` | 5.8 : 1  | ✅ AA  |

> **Regla de oro:** Nunca usar ember (#EA580C) como texto sobre blanco — el contraste es insuficiente.
> Usar ember solo en dark backgrounds o como elemento decorativo.
