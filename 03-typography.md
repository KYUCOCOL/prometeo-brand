# 03 · Tipografía — PROMETEO

La tipografía de PROMETEO combina **poder geométrico** con **claridad técnica**.
Tres fuentes con roles perfectamente diferenciados.

---

## Sistema tipográfico

### Fuente 1 — Space Grotesk · Display / Headings

**Rol:** Títulos, nombres de módulos, números grandes, hero sections.

**¿Por qué?**
Space Grotesk tiene un carácter geométrico-humanista con rasgos únicos
(las terminaciones angulares, la "r" y "g" con carácter propio)
que le dan personalidad sin sacrificar legibilidad.
Es moderna, poderosa y diferente sin ser excéntrica.

```
Familia: Space Grotesk
Pesos usados: 300 (Light) · 400 (Regular) · 500 (Medium) · 600 (SemiBold) · 700 (Bold)
Fuente Google: https://fonts.google.com/specimen/Space+Grotesk
Variable font: ✅ soportado
```

**Ejemplos:**
```
PROMETEO                           ← 700, tracking-wider, uppercase
Diseño Estructural NSR-10         ← 600, normal
Proyecto: Torre Residencial B     ← 500, normal
```

### Fuente 2 — Inter · Body / UI

**Rol:** Párrafos, labels, formularios, texto de interfaz, tablas.

**¿Por qué?**
Inter fue diseñada específicamente para pantallas. Es la fuente más legible
en interfaces digitales, con métricas optimizadas para densidades de píxeles modernas.
Ya está en uso en la app — la mantenemos como base sólida.

```
Familia: Inter
Pesos usados: 400 (Regular) · 500 (Medium) · 600 (SemiBold)
Fuente Google: https://fonts.google.com/specimen/Inter
Variable font: ✅ soportado (Inter Variable)
```

### Fuente 3 — JetBrains Mono · Code / Data

**Rol:** Valores numéricos de cálculo, fórmulas, código, valores de parámetros.

**¿Por qué?**
En una app de ingeniería, los números son protagonistas.
JetBrains Mono los presenta con claridad técnica máxima.
Ya está en uso — reforzamos su rol.

```
Familia: JetBrains Mono
Pesos usados: 400 (Regular) · 500 (Medium)
Fuente Google: https://fonts.google.com/specimen/JetBrains+Mono
```

---

## Importación (Google Fonts)

```html
<!-- En index.html <head> -->
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@300;400;500;600;700&family=Inter:wght@400;500;600&family=JetBrains+Mono:wght@400;500&display=swap" rel="stylesheet">
```

---

## Escala tipográfica (Type Scale)

Basada en la escala modular 1.25 (Major Third):

| Token | Tamaño | Line height | Font | Peso | Uso |
|-------|--------|-------------|------|------|-----|
| `display-2xl` | 72px / 4.5rem | 1.1 | Space Grotesk | 700 | Hero hero |
| `display-xl` | 60px / 3.75rem | 1.15 | Space Grotesk | 700 | Hero principal |
| `display-lg` | 48px / 3rem | 1.2 | Space Grotesk | 700 | Títulos de sección |
| `display-md` | 36px / 2.25rem | 1.25 | Space Grotesk | 600 | H1 de página |
| `display-sm` | 30px / 1.875rem | 1.3 | Space Grotesk | 600 | H2 de módulo |
| `heading-xl` | 24px / 1.5rem | 1.35 | Space Grotesk | 600 | H3 sección |
| `heading-lg` | 20px / 1.25rem | 1.4 | Space Grotesk | 600 | H4 subsección |
| `heading-md` | 18px / 1.125rem | 1.5 | Inter | 600 | Labels de panel |
| `heading-sm` | 16px / 1rem | 1.5 | Inter | 600 | Labels de input |
| `body-xl` | 18px / 1.125rem | 1.7 | Inter | 400 | Texto largo |
| `body-lg` | 16px / 1rem | 1.6 | Inter | 400 | Texto principal |
| `body-md` | 14px / 0.875rem | 1.6 | Inter | 400 | Texto UI |
| `body-sm` | 13px / 0.8125rem | 1.5 | Inter | 400 | Texto denso |
| `body-xs` | 12px / 0.75rem | 1.5 | Inter | 400 | Labels pequeños |
| `code-lg` | 16px / 1rem | 1.7 | JetBrains Mono | 500 | Fórmulas grandes |
| `code-md` | 14px / 0.875rem | 1.6 | JetBrains Mono | 400 | Valores numéricos |
| `code-sm` | 12px / 0.75rem | 1.5 | JetBrains Mono | 400 | Referencias ACI |

---

## Tailwind config — Typography

```js
// tailwind.config.ts
fontFamily: {
  display: ['Space Grotesk', 'system-ui', 'sans-serif'],
  sans:    ['Inter', 'system-ui', 'sans-serif'],
  mono:    ['JetBrains Mono', 'Consolas', 'monospace'],
},
fontSize: {
  '2xs':       ['0.625rem',  { lineHeight: '1rem' }],
  'xs':        ['0.75rem',   { lineHeight: '1.125rem' }],
  'sm':        ['0.8125rem', { lineHeight: '1.25rem' }],
  'base':      ['0.875rem',  { lineHeight: '1.375rem' }],
  'md':        ['1rem',      { lineHeight: '1.5rem' }],
  'lg':        ['1.125rem',  { lineHeight: '1.75rem' }],
  'xl':        ['1.25rem',   { lineHeight: '1.875rem' }],
  '2xl':       ['1.5rem',    { lineHeight: '2rem' }],
  '3xl':       ['1.875rem',  { lineHeight: '2.25rem' }],
  '4xl':       ['2.25rem',   { lineHeight: '2.5rem' }],
  '5xl':       ['3rem',      { lineHeight: '1.2' }],
  '6xl':       ['3.75rem',   { lineHeight: '1.15' }],
  '7xl':       ['4.5rem',    { lineHeight: '1.1' }],
},
```

---

## Patrones tipográficos clave

### Números de cálculo (el corazón de la app)

Los valores numéricos son los protagonistas absolutos.
Usar siempre JetBrains Mono con tamaño prominente:

```tsx
// Valor de resultado principal
<div className="flex items-baseline gap-2">
  <span className="font-mono text-4xl font-medium text-pure">8.40</span>
  <span className="font-mono text-lg text-muted">cm²</span>
</div>

// Etiqueta + valor en tabla
<div>
  <p className="text-xs text-muted font-sans uppercase tracking-wider">As requerida</p>
  <p className="text-2xl font-mono font-medium text-pure">8.40 <span className="text-sm text-muted">cm²</span></p>
</div>
```

### Referencias normativas

```tsx
// Cita ACI / NSR-10
<span className="font-mono text-xs text-celestial/70 bg-celestial/10 px-2 py-0.5 rounded">
  ACI 318-19 §9.6.1.2
</span>
```

### Jerarquía de página

```tsx
// Título de página
<h1 className="font-display text-4xl font-bold text-pure tracking-tight">
  Diseño de Flexión
</h1>

// Subtítulo / breadcrumb
<p className="font-sans text-sm text-muted mt-1">
  Proyecto Torre B · Viga VP-12 · Piso 3
</p>

// Sección dentro de página
<h2 className="font-display text-xl font-semibold text-pure mt-8 mb-4">
  Paso 2 — Bastones por zona
</h2>
```

### Hero de landing page

```tsx
// Display grande con gradiente de texto
<h1 className="font-display text-7xl font-bold leading-none tracking-tight">
  <span className="text-pure">El fuego del</span>{' '}
  <span className="bg-gradient-to-r from-ember to-gold bg-clip-text text-transparent">
    conocimiento estructural
  </span>
</h1>
```

---

## Reglas de uso

### ✅ Hacer
- Space Grotesk para todo título y display
- Inter para todo texto de interfaz y formularios
- JetBrains Mono para todo número de ingeniería y referencia normativa
- Gradiente de color solo en texto de display grande (mínimo 36px)
- `tracking-tight` en títulos grandes (36px+)
- `tracking-wider` + `uppercase` en labels de sección pequeños

### ❌ Nunca
- Mezclar Space Grotesk con otro display font
- Usar Inter para números de cálculo (perder la claridad de Mono)
- Texto con gradiente en tamaños menores a 24px
- Bold en texto de párrafo (solo en labels y títulos)
- Texto semibold en JetBrains Mono — usar regular o medium
