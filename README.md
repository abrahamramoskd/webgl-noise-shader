# 🌊 WebGL Noise Shader — Generative Art Interactivo

![WebGL2](https://img.shields.io/badge/WebGL2-nativo-e44d26?style=flat-square)
![GLSL](https://img.shields.io/badge/GLSL-shaders-6c63ff?style=flat-square)
![Sin dependencias](https://img.shields.io/badge/dependencias-ninguna-2ed573?style=flat-square)
![License](https://img.shields.io/badge/licencia-MIT-6e9ef0?style=flat-square)

Arte generativo en tiempo real usando WebGL2 y ruido Simplex 3D. El mouse controla la escala del patrón y la velocidad de animación. Cada clic cambia el esquema de colores y el tipo de onda — infinitas combinaciones.

## ✨ Live Demo

👉 **[Ver demo en vivo](https://abrahamramoskd.github.io/webgl-noise-shader/index.html)**


## 🎮 Controles

| Acción | Efecto |
|--------|--------|
| Mover mouse **horizontalmente** | Controla la escala del patrón (zoom del ruido) |
| Mover mouse **verticalmente** | Controla la velocidad de animación |
| **Clic** | Cambia el esquema de colores y tipo de onda |

## 🎨 Modos de onda

El shader alterna entre 3 patrones distintos al hacer clic:

- **Color plano** — superficie de color uniforme generada por el ruido
- **Onda suave** — transición suavizada con función coseno
- **Onda cuadrada** — bordes duros, efecto de bandas de contraste

Cada modo se combina con una paleta de colores generada aleatoriamente: blanco, bicolor, color uniforme saturado, o multicolor aleatorio.

## 🛠️ Tecnologías

- **WebGL2** — renderizado de alta performance directamente en GPU
- **GLSL ES 3.0** — vertex shader + fragment shader escritos a mano
- **Simplex Noise 3D** — algoritmo de ruido procedural suave (implementado en GLSL)
- **Canvas API** — elemento de pantalla completa adaptable al resize
- HTML + JavaScript puro — sin librerías ni frameworks

## ⚙️ Cómo funciona

```
Mouse X ──► uniform "scale"  ──► fragment shader ──► zoom del ruido
Mouse Y ──► velocidad dt     ──► uniform "time"   ──► animación
Clic    ──► uniform "pattern" + hueTb (paleta)    ──► modo visual
```

El fragment shader evalúa `snoise(vec3(uv * scale, time))` por cada píxel, mapea el resultado a un índice en una tabla de 15 colores (`hueTb`), y aplica el patrón de onda seleccionado antes de escribir el color final.

## 📁 Estructura

```
webgl-noise-shader/
├── index.html    ← Canvas + estilos
└── script.js     ← WebGL2, shaders GLSL y lógica de interacción
```

## 🚀 Uso

Solo abre `index.html` en cualquier navegador moderno con soporte WebGL2 (Chrome, Firefox, Edge, Safari 15+). No requiere servidor ni instalación.

## 📄 Licencia

MIT — úsalo en lo que quieras, personal o comercial.

---

Hecho con ❤️ por [abrahamramoskd](https://github.com/abrahamramoskd)  
Si te fue útil, dale una ⭐ al repo!
