# Quiz 8 – Design Research
### IDEA9103 | Tutorial 3 | Nishant

---

## Part 1: Imaging Technique Inspiration

### 🎨 Perlin Noise Flow Fields
*Inspired by **Fidenza** — generative art by Tyler Hobbs (2021)*

![Fidenza by Tyler Hobbs – coloured curves flowing in organic wave-like patterns across a canvas](https://media.artblocks.io/78000467.png)

![A second Fidenza output showing dense, directional brushstroke-like curves with rich layered colour](https://media.artblocks.io/78000577.png)

*Fidenza* uses algorithmic flow fields to guide thousands of coloured curves across the canvas, producing textile-like compositions that feel simultaneously mathematical and handcrafted. I am drawn to how controlled randomness creates emergent complexity — each curve is individually simple, yet collectively they form rich, evolving textures. For my project, I want to incorporate this directional, layered flow aesthetic: using noise-driven particle paths to build visual depth and a sense of organic movement. This technique suits the assignment because it balances precision with warmth, and scales elegantly in complexity — from a minimal sketch to a fully expressive piece.

---

## Part 2: Coding Technique Exploration

### 💻 Perlin Noise — `noise()` in p5.js

![A flow field built in p5.js — particle trails steered by a Perlin noise vector field, creating smooth, flowing paths across the canvas](https://thecodingtrain.com/images/challenges/24.jpg)

p5.js provides a built-in `noise()` function that returns smoothly interpolated pseudo-random values. Unlike `random()`, adjacent calls to `noise()` return similar results, creating the continuous, gradient-like variation needed to build a flow field. By sampling noise at each grid position and mapping the output to an angle, a direction vector is assigned to every point on the canvas. Particles following these vectors naturally trace the flowing, curved paths characteristic of Fidenza-style generative art — organic yet mathematically governed.

**Example code:** [The Coding Train – Perlin Noise Flow Field (GitHub)](https://github.com/CodingTrain/Coding-Challenges/tree/main/024_PerlinNoiseFlowField/P5)

**Live demo / try it yourself:** [p5.js Web Editor – Flow Field Sketch](https://editor.p5js.org/codingtrain/sketches/ObV1hSYB)

---

*References: Tyler Hobbs, [Fidenza](https://tylerxhobbs.com/fidenza) (2021) | [The Coding Train](https://thecodingtrain.com/) | [p5.js](https://p5js.org/)*
