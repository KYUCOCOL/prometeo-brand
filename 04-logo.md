# 04 · Logo — PROMETEO

---

## Concepto

El logo de PROMETEO captura el momento exacto del mito:
**la llama descendiendo del Olimpo hacia las manos humanas.**

Abstractamente, el símbolo es también una **sección transversal de viga**
vista desde arriba — la forma en I (I-beam / viga I) —
con una llama surgiendo de su núcleo.

*El ingeniero que lo vea verá una viga. El filósofo verá el fuego de Prometeo.*

---

## Símbolo — El Ícono

### Forma principal
Una **"P" estilizada** compuesta por:
1. Una columna vertical recta (el pilar, la firmeza)
2. Un arco superior que se abre hacia la derecha y termina en **llama** (el fuego)

Alternativamente (variante geométrica):
- Tres líneas horizontales convergentes hacia arriba,
  formando una **llama abstracta** que también evoca barras de refuerzo paralelas
- Inscrita en un **hexágono** (la geometría más eficiente de la naturaleza,
  usada en estructuras desde las abejas hasta el carbono)

### Geometría del símbolo
```
     ╱‾‾‾╲
    ╱ 🔥  ╲        ← llama en el vértice
   ╱────────╲      ← sección superior (ala de viga)
   │        │      ← alma de viga (web)
   │   ⬡   │      ← hexágono central (precisión, naturaleza)
   │        │
   ╲────────╱      ← sección inferior (ala de viga)
```

### Interpretación doble
```
Vista del ingeniero:        Vista del filósofo:
┌──────────────┐            ┌──────────────┐
│   Sección    │            │  Antorcha de │
│   de viga    │            │  Prometeo    │
│   en I (H)   │            │  encendida   │
└──────────────┘            └──────────────┘
          ↘ mismo símbolo ↙
```

---

## Logotipo (símbolo + wordmark)

### Versión horizontal (principal)

```
  ⬡🔥  PROMETEO
       ─────────────
       Diseño Estructural
```

- **Símbolo:** 40×40px (en texto 16px)
- **Wordmark:** "PROMETEO" en Space Grotesk 700, tracking-widest, uppercase
- **Tagline:** "Diseño Estructural" en Space Grotesk 300, tracking-wide (opcional)
- **Color:** símbolo en gradiente Ember→Gold, texto en Pure (#F9FAFB)

### Versión stacked (para uso vertical / avatar)

```
    ⬡🔥
  PROMETEO
```

### Versión solo símbolo (favicon, ícono de app)

El hexágono con llama interna. Funciona en 16×16px.

---

## SVG Reference — Símbolo base

```svg
<!-- PROMETEO Logo Symbol — Referencia para diseñador -->
<svg viewBox="0 0 48 48" fill="none" xmlns="http://www.w3.org/2000/svg">
  <defs>
    <linearGradient id="fire" x1="0%" y1="100%" x2="100%" y2="0%">
      <stop offset="0%" style="stop-color:#EA580C"/>
      <stop offset="100%" style="stop-color:#F59E0B"/>
    </linearGradient>
    <linearGradient id="struct" x1="0%" y1="0%" x2="0%" y2="100%">
      <stop offset="0%" style="stop-color:#3B82F6"/>
      <stop offset="100%" style="stop-color:#7C3AED"/>
    </linearGradient>
  </defs>

  <!-- Hexágono exterior -->
  <path d="M24 2 L42 12 L42 36 L24 46 L6 36 L6 12 Z"
        fill="none" stroke="url(#struct)" stroke-width="2"/>

  <!-- Alma de viga (vertical) -->
  <rect x="22" y="14" width="4" height="20"
        fill="url(#struct)" opacity="0.8"/>

  <!-- Alas de viga (horizontales) -->
  <rect x="14" y="11" width="20" height="4" rx="1" fill="url(#struct)"/>
  <rect x="14" y="33" width="20" height="4" rx="1" fill="url(#struct)"/>

  <!-- Llama central -->
  <path d="M24 10 C24 10 18 16 20 22 C21 25 23 24 24 28 C25 24 27 25 28 22 C30 16 24 10 24 10 Z"
        fill="url(#fire)"/>
</svg>
```

---

## Variantes de color del logo

| Variante | Fondo | Símbolo | Texto | Uso |
|----------|-------|---------|-------|-----|
| **Principal dark** | `#0D1526` | Ember→Gold gradient | `#F9FAFB` | App principal, dark UI |
| **Principal light** | `#FFFFFF` | Ember→Gold gradient | `#050A18` | Marketing, documentos claros |
| **Monochrome white** | Transparente | `#FFFFFF` | `#FFFFFF` | Sobre fondos oscuros, merchandising |
| **Monochrome dark** | Transparente | `#050A18` | `#050A18` | Documentos impresos |
| **Ember solid** | `#EA580C` | `#FFFFFF` | `#FFFFFF` | CTAs, botones especiales |
| **Favicon** | `#0D1526` | Ember→Gold | — | 16×16, 32×32, 180×180 |

---

## Zona de exclusión (Clear Space)

```
     ╔═══════════════════════════════╗
     ║  ← 1× altura del símbolo →   ║
     ║                               ║
     ║     ⬡🔥  PROMETEO            ║
     ║                               ║
     ║  ← igual espacio en todos →   ║
     ╚═══════════════════════════════╝
```

La zona de exclusión mínima es **igual a la altura del símbolo en todas las direcciones**.
Nunca colocar otro elemento dentro de esta zona.

---

## Tamaños mínimos

| Medio | Tamaño mínimo | Notas |
|-------|--------------|-------|
| Digital — logo completo | 120px de ancho | Wordmark legible |
| Digital — solo símbolo | 24px | Favicon, ícono de app |
| Impreso — logo completo | 30mm de ancho | Offset printing |
| Impreso — solo símbolo | 8mm | Sello, membrete |

---

## Lo que nunca hacer con el logo

- ❌ Rotar o inclinar el logo
- ❌ Cambiar las proporciones entre símbolo y wordmark
- ❌ Usar colores no aprobados (especialmente colores "planos" sin gradiente en el símbolo)
- ❌ Añadir sombra drop-shadow al logo
- ❌ Colocar el logo sobre fondos que no tengan contraste suficiente
- ❌ Usar el wordmark solo, sin el símbolo
- ❌ Escribir "prometeo" en minúsculas en el logo
- ❌ Agregar efectos de brillo, glow excesivo o 3D

---

## Iconografía del sistema

El sistema de iconos usa **Lucide React** (ya integrado con shadcn/ui).
Para iconos específicos del dominio estructural, se pueden crear SVGs custom
siguiendo estas reglas:

- Stroke width: 1.5px (igual que Lucide)
- Corner radius: igual al sistema
- Color: hereda del texto padre (`currentColor`)
- Tamaños: 16px · 20px · 24px · 32px
- Nunca usar fill en iconos del sistema (solo stroke)
