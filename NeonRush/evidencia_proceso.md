# Evidencia de Proceso de Desarrollo: NEON RUSH

Este documento registra la conversación y el proceso de diseño y desarrollo llevado a cabo para la creación del videojuego **NEON RUSH**.

---

## 📅 Sesión 1: Conceptualización e Ideas de Negocio
**Fecha/Hora:** 23 de Junio de 2026

### **Usuario:**
> quiero crear un juego recreativo sin fines academicos y unicamente de lucro, que me recomiendas?

### **Asistente (Antigravity):**
Presentó un análisis de géneros populares y rentables, destacando:
*   **Géneros Rentables:** Casual/Hyper-casual (Flappy Bird, Candy Crush), Endless Runner (Subway Surfers), Tower Defense y Puzzles.
*   **Monetización:** Modelos Free-to-Play con anuncios, Compras in-app (skins, boosters) y versiones premium.
*   **Recomendación Principal:** Un juego Hyper-casual por su bajo coste de desarrollo, alta retención y fácil monetización.

---

### **Usuario:**
> cual es el mas impactante que podrias crear?

### **Asistente (Antigravity):**
Propuso **"VOID BREAKER"**, un shooter espacial de estilo Roguelike con generación procedural, estética cyberpunk/cósmica, partículas dinámicas y físicas de movimiento en Canvas.

---

### **Usuario:**
> y si hacemos algo de carreras entre bots y el usuario?

### **Asistente (Antigravity):**
Aceptó el reto y procedió a programar la primera versión jugable de **NEON RUSH** utilizando HTML5 Canvas puro y CSS vanilla, con las siguientes características iniciales:
*   Pistas calculadas con curvas matemáticas Catmull-Rom.
*   Inteligencia Artificial para 3 bots competidores.
*   Efectos visuales de neón (cyan y magenta) y partículas de escape.
*   Controles iniciales adaptados para teclado de computadora (`W, A, S, D` / Flechas + `Espacio` para Boost).

El archivo inicial se creó en: `NeonRush/index.html`.

---

## 📅 Sesión 2: Adaptabilidad Móvil y Controles Táctiles
**Fecha/Hora:** 30 de Junio de 2026

### **Usuario:**
> sabes algo? el juego me gusta pero no se puede jugar en celular porque funciona con los botones de un teclado

### **Asistente (Antigravity):**
Actualizó el código fuente de **NEON RUSH** agregando:
1.  **Detección Automática de Dispositivo:** Lógica en JavaScript para detectar pantallas táctiles (`ontouchstart`).
2.  **Controles en Pantalla (Mobile HUD):**
    *   Botones de dirección a la izquierda (`←`, `→`).
    *   Botones de acción a la derecha (`GO` para acelerar, `brake` para frenar/reversa y `⚡` para turbo).
3.  **Diseño Adaptable (Responsive):** Reglas CSS que muestran los controles táctiles únicamente en dispositivos móviles u orientaciones simuladas y ocultan las leyendas de teclado.

---

## 🛠️ Tecnologías y Estructura Utilizada

*   **Motor Gráfico:** Canvas 2D API (JavaScript Puro) para renderizado rápido sin dependencias externas.
*   **Matemáticas de Pista:** Interpolación Catmull-Rom para el suavizado de la carretera.
*   **Estilo Visual:** CSS3 con propiedades `backdrop-filter` (glassmorphism) y sombras de neón (`shadowBlur`).
*   **Controladores:** Manejo de eventos `keydown`/`keyup` en paralelo con `touchstart`/`touchend`/`mousedown`/`mouseup` para soporte dual fluido (móvil y escritorio).
