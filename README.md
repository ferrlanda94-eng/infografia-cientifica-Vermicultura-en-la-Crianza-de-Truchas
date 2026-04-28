```markdown
# Vermicultura en la Crianza de Truchas — Infografía Interactiva

Infografía científica interactiva que visualiza datos clave sobre el uso de **lombrices (*Eisenia fetida*)** como alternativa sostenible en la alimentación de truchas arcoiris. Cada tarjeta contiene un gráfico estadístico animado que se activa al hacer clic en el ícono.

---

## Estructura del proyecto

```
vermicultura-infografia/
│
├── index.html          ← Archivo único con HTML, CSS y JS embebidos
│
├── README.md           ← Este archivo
│
└── (sin dependencias externas)
```

El proyecto es **un solo archivo HTML** autocontenido. No requiere carpetas adicionales, archivos de configuración ni pasos de compilación.

### Secciones internas del archivo

| Sección | Contenido |
|---|---|
| `<style>` | Variables CSS, diseño de tarjetas, grid responsive, animaciones, fondo atmosférico |
| `<body>` | Header, 8 tarjetas con íconos + canvas, footer con fuente y autoría |
| `<script>` | Sistema de partículas, observer de entrada, despachador de gráficos, 8 funciones de dibujo Canvas |

---

## Tecnologías utilizadas

| Tecnología | Uso en el proyecto |
|---|---|
| **HTML5** | Estructura semántica con `<header>`, `<section>`, `<article>`, `<footer>` |
| **CSS3** | Variables custom, Grid responsive, `backdrop-filter`, `@keyframes`, transiciones, `@font-face` |
| **JavaScript puro** | `CanvasRenderingContext2D`, `requestAnimationFrame`, `IntersectionObserver`, delegación de eventos |
| **Google Fonts** | Tipografías *Playfair Display* (títulos) y *DM Sans* (cuerpo) |
| **Fuente personalizada** | *MisIconos* — glyphs como pictogramas (`B`=lombriz, `I`=reciclaje, `D`=agua, `H`=pez, `E`=alimento, `C`=costos) |

### Lo que **NO** se usa

- Frameworks (React, Vue, Angular)
- Librerías de gráficos (Chart.js, D3.js)
- Preprocesadores CSS (Sass, Less)
- Bundlers (Webpack, Vite)
- Dependencias npm

---

## Los 8 gráficos

Todos dibujados con Canvas 2D nativo y animados progresivamente:

| # | Tipo | Dato | Descripción |
|---|---|---|---|
| 0 | Barras verticales | 54.6% – 62.2% | Rango de proteína cruda en lombriz |
| 1 | Circular (pastel) | 45% – 60% | Reducción de nutrientes en el agua |
| 2 | Rango visual (min-max) | 10°C – 18°C | Temperatura óptima para truchas |
| 3 | Gauge (semicírculo) | >6 mg/L | Oxígeno disuelto mínimo |
| 4 | Dona | 38% | Proteína del alimento comercial base |
| 5 | Barras múltiples | 6 – 10 veces | Reutilización de agua con/sin lombriz |
| 6 | Barras horizontales | $1.00 – $2.00 | Costo comparativo por kilo |
| 7 | Línea de progreso | 1 kg | Evolución del peso por semana |

---

## Cómo visualizar localmente

### Opción 1 — Doble clic (la más rápida)

1. Descarga el archivo `index.html`
2. Haz doble clic sobre él
3. Se abrirá en tu navegador predeterminado

### Opción 2 — Servidor local con Python

```bash
# Navega a la carpeta del proyecto
cd vermicultura-infografia

# Python 3
python -m http.server 8080

# Python 2 (legacy)
python -m SimpleHTTPServer 8080
```

Luego abre `http://localhost:8080` en tu navegador.

### Opción 3 — Servidor local con Node.js

```bash
# Si tienes npx disponible (viene con Node.js)
npx serve .

# O instala serve globalmente
npm install -g serve
serve .
```

### Opción 4 — Extensión Live Server (VS Code)

1. Instala la extensión **Live Server** en VS Code
2. Abre `index.html`
3. Haz clic derecho → **Open with Live Server**

> **Nota sobre la fuente:** Los íconos se cargan desde una URL externa de GitHub Raw. Se requiere conexión a internet para que los pictogramas se rendericen correctamente. Si no hay conexión, los íconos mostrarán la letra de respaldo.

---

## Interacción

- **Clic en un ícono** → revela el gráfico animado de esa tarjeta y oculta cualquier otro abierto
- **Segundo clic en el mismo ícono** → cierra el gráfico
- **Hover sobre tarjetas** → efecto de elevación con escala
- **Teclado** → los íconos son focuseables; activar con `Enter` o `Espacio`

---

## Compatibilidad

| Navegador | Soporte |
|---|---|
| Chrome 90+ | Completo |
| Firefox 90+ | Completo |
| Safari 15+ | Completo |
| Edge 90+ | Completo |
| Navegadores móviles | Completo (grid adaptativo) |

Se respeta `prefers-reduced-motion` desactivando animaciones para usuarios que lo soliciten.

---

## Créditos

- **Fuente de datos:** Stanford University Open Virtual Assistant Lab. (2024)
- **Diseño y desarrollo:** Fernanda Landa Quispe
- **Fuente de íconos:** [ArianaLanda MyFont](https://github.com/ferrlanda94-eng/ArianaLanda_Myfont) por Fernanda Landa Quispe

---

## Licencia

Este proyecto es de carácter educativo y científico. Los datos presentados provienen de la fuente citada arriba. El código fuente puede ser utilizado y adaptado con fines académicos.
```