# Interactive Flower Garden — L-System & Computer Vision

[![Live Demo](https://img.shields.io/badge/Live_Demo-Webcam_&_Mouse_Controlled-00C853?style=flat&logo=github)](https://aayansheraz.github.io/interactive-flowers/)
[![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-F7DF1E?style=flat&logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![HTML5 Canvas](https://img.shields.io/badge/HTML5_Canvas-Generative_Art-E34F26?style=flat&logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/API/Canvas_API)
[![MediaPipe Vision](https://img.shields.io/badge/MediaPipe-Hand_Tracking-0097A7?style=flat&logo=google)](https://developers.google.com/mediapipe)

**[🚀 Experience Live Interactive Hand-Tracked Garden →](https://aayansheraz.github.io/interactive-flowers/)**

![Interactive Flowers Screenshot](.github/screenshot.png)

A generative web application inspired by TouchDesigner creative coding principles. Features an algorithmic **L-system** plant structure drawn with turtle graphics on HTML5 Canvas. The plant grows procedurally from a seed, swaying and blooming dynamically via real-time browser hand tracking powered by **Google MediaPipe Vision**.

---

## 🌟 Algorithmic & Interaction Mechanics

- **L-System Generative Grammar:** Recursive production rule `X -> F[+X][-X]` expanded 4 iterations, rendering procedural branch tips with glowing lotus sprites.
- **MediaPipe Hand Gesture Control:** Browser-based `HandLandmarker` tracking hand coordinates for wind velocity (X-axis movement) and pinch distance (bloom state).
- **Mouse Fallback Interface:** Full fall-back support for non-webcam environments binding cursor X/Y coordinates to wind and bloom triggers.

---

## 💻 Local Execution

Open `index.html` directly in any web browser or serve with static server:

```bash
npx serve .
```

---

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
