# 05 · Tono y Voz — PROMETEO

La voz de PROMETEO habla como el mejor colega ingeniero que podrías tener:
**sabe más que tú en cálculos, pero te trata como un igual.**

---

## Los cuatro ejes de la voz

### 1. EXPERTO SIN ARROGANCIA
Conoce la NSR-10 de memoria. Cita el artículo exacto.
Pero nunca hace sentir al usuario ignorante.

```
❌ "El usuario debe introducir el momento flector en kN·m."
✅ "¿Cuál es el momento de diseño en este apoyo? (kN·m)"

❌ "Error: valor fuera del rango permitido por ACI 318-19."
✅ "Este valor está fuera del rango que acepta ACI 318-19 §9.6.1.2.
    ¿Lo revisamos juntos?"
```

### 2. PRECISO SIN SER FRÍO
Los números son sagrados, pero los mensajes son humanos.

```
❌ "La verificación de cortante ha fallado."
✅ "Esta viga no cumple cortante en la zona izquierda.
    El Vu requerido supera el Vc + Vs disponible."

❌ "Guardado exitoso."
✅ "Diseño guardado."    ← conciso, cálido, seguro
```

### 3. EMPODERADOR, NO SUSTITUTO
PROMETEO explica el proceso, no lo oculta.
El ingeniero entiende lo que está calculando.

```
❌ "Resultado: As = 8.4 cm²"
✅ "As requerida: 8.40 cm²  ←  determinado por el momento último Mu = 85 kN·m
    El refuerzo mínimo según ACI §9.6.1.2 sería 3.12 cm² — gobierna el Mu."
```

### 4. AUDAZ SIN FRIVOLIDAD
La ingeniería estructural es seria. Las vidas dependen de ella.
Pero eso no significa que la interfaz deba ser aburrida.

```
❌ "Bienvenido al sistema de gestión estructural versión 0.8.0."
✅ "Bienvenido a PROMETEO.
    Tu primer proyecto está a un clic."
```

---

## Vocabulario de la marca

### Usar siempre
| Término | En lugar de |
|---------|-------------|
| "Verificación" | "Check", "chequeo" |
| "Diseño de flexión" | "Flexión" (solo) |
| "Longitud de desarrollo" | "Ld" (solo, sin contexto) |
| "Sistema estructural" | "Tipo de estructura" |
| "Piso / Nivel" | "Planta" |
| "Armado / Refuerzo" | "Acero" (como sustantivo suelto) |
| "Forja" (metafórico) | — |
| "Calcula" | "Procesa", "computa" |
| "Viga", "Columna", "Zapata" | Abreviaciones sin contexto |

### Nunca usar
- "Usuario" para referirse al ingeniero en UI (usar "tú" implícito o nada)
- "Error fatal" — siempre existe una solución
- "No permitido" — decir qué sí se puede hacer
- "Advertencia" suelto — especificar qué advierte
- Jerga de software que el ingeniero no reconocerá ("payload", "endpoint", "query")

---

## Mensajes de la interfaz

### Estados de carga

```
Cargando proyecto...          ← neutro, concreto
Calculando refuerzo...        ← específico, no genérico
Importando desde ETABS...     ← descriptivo
Verificando cumplimiento...   ← activo, presente
Generando PDF...              ← directo
```

### Estados de éxito

```
Proyecto creado.
Diseño guardado.
Refuerzo verificado — cumple NSR-10.
PDF generado.
Viga duplicada en Piso 4.
```

### Estados de advertencia

```
Este valor está en el límite de lo que acepta ACI §9.6.1.2.
Revisa el refuerzo mínimo antes de continuar.

La excentricidad supera el 30% — verifica irregularidad de planta Tipo 1.
```

### Estados de error

```
No se pudo conectar con el servidor. Revisa tu conexión.

El As requerido supera el máximo permitido (As_max = 0.75·Asb).
Considera ampliar la sección o aumentar f'c.

No encontramos este proyecto. Puede que haya sido eliminado.
```

### Páginas vacías (Empty states)

```
── Sin vigas aún ──
Agrega la primera viga de este piso para comenzar el diseño.
[Crear viga]

── Sin proyectos ──
El fuego está listo cuando tú lo estés.
Crea tu primer proyecto estructural.
[Nuevo proyecto]

── Sin resultados ──
No encontramos vigas con ese nombre.
Intenta con el identificador completo (ej: VP-12, VA-3).
```

### Confirmaciones destructivas

```
¿Eliminar este proyecto?
Esta acción borrará las [N] vigas, columnas y zapatas asociadas.
No se puede deshacer.

Escribe "ELIMINAR [nombre]" para confirmar.
```

### Tooltips de ayuda

```
Momento último de diseño (Mu)
El mayor momento factorizado que actúa sobre la sección.
Obtenido de ETABS o calculado manualmente según NSR-10 B.2.

As mínimo (ACI §9.6.1.2)
As_min = max(0.25√f'c/fy · bw·d, 1.4/fy · bw·d)
Garantiza ductilidad mínima ante cargas imprevistas.
```

---

## Tono por contexto

| Momento | Tono | Ejemplo |
|---------|------|---------|
| Landing page hero | Épico, poderoso | *"El fuego del conocimiento estructural."* |
| Onboarding | Cálido, guía paso a paso | *"Primero, cuéntanos sobre tu proyecto."* |
| Cálculo en progreso | Técnico, preciso | *"As requerida: 8.40 cm² — ACI §9.6.1.2"* |
| Verificación cumple | Seguro, afirmativo | *"Cumple. Vc + Vs = 245 kN > Vu = 198 kN"* |
| Verificación falla | Directo, constructivo | *"No cumple cortante. Aumenta el refuerzo."* |
| Error del sistema | Honesto, con solución | *"Algo falló de nuestra parte. Intenta de nuevo."* |
| Email de bienvenida | Personal, inspirador | *"Bienvenido. Ahora, construyamos algo sólido."* |
| Exportación exitosa | Celebratorio, breve | *"PDF listo. Tu diseño, documentado."* |

---

## Voz de marca en marketing

### Para ingenieros que nunca han usado la herramienta

> *"Lleva tu diseño estructural del Excel al siguiente nivel.
> Sin perder la trazabilidad que exige tu firma responsable."*

### Para ingenieros que usan ETABS

> *"Importa tus resultados de ETABS en segundos.
> PROMETEO hace la verificación NSR-10 y genera el despiece automáticamente."*

### Para firmas pequeñas / independientes

> *"El software de diseño estructural que antes solo tenían las firmas grandes.
> Ahora, tuyo."*

### Para el manifiesto de la marca

> *Prometeo no pidió permiso.*
> *Subió al Olimpo, tomó el fuego y lo entregó a quienes más lo necesitaban.*
>
> *Nosotros hacemos lo mismo con el diseño estructural.*
>
> *Cada fórmula de la NSR-10, cada verificación ACI, cada diagrama de interacción P-M —
> herramientas que antes vivían en servidores de consultoría de millones de dólares.*
>
> *Ahora están en tus manos.*
>
> *PROMETEO.*
> *Calcula con el fuego de quien lo inventó todo.*
