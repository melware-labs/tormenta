# 🌩️ Tormenta — Experimento con Three.js

Una esfera de **9.000 partículas** con shaders propios (vértice y fragmento escritos a mano) que respira, gira despacio y reacciona al cursor y al scroll.

![Tormenta preview](https://raw.githubusercontent.com/melware-labs/tormenta/main/preview.png)

## ✨ Qué hace

- Distribución uniforme de puntos sobre una esfera usando el **método de Marsaglia**
- **Shader de vértices**: cada punto respira y gira a su propio ritmo
- **Shader de fragmentos**: degradado de tres colores según la distancia al centro
- **Interacción**: el cursor mueve la cámara (paralaje) y el scroll acerca el punto de vista (zoom)

## 🛠️ Stack

- [Three.js](https://threejs.org/) v0.160
- GLSL (shaders escritos a mano)
- WebGL
- Vanilla HTML/JS (sin bundler)

## 🚀 Ver en vivo

Este experimento forma parte de mi portfolio. Puedes verlo funcionando en:

👉 [melware-labs.dev/experimentos/tormenta](https://melware-labs.dev/experimentos/tormenta)

## 📂 Estructura

```
├── index.html     # Página autocontenida con el experimento
└── README.md      # Este archivo
```

## 🧠 Notas técnicas

- La página es **autocontenida**: no usa el layout del portfolio ni su CSS. El efecto necesita el viewport entero.
- Respeta `prefers-reduced-motion`: si está activada, la animación se detiene.
- El WebGL se comprueba al arrancar y muestra un mensaje si no está disponible.

## 👩‍💻 Autora

**Melany Martínez** — [@melware-labs](https://github.com/melware-labs)

Parte de [Melware Labs](https://github.com/melware-labs) 🔬
