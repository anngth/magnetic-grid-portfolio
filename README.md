# Algorithmic Compass

Build a single-page personal portfolio website with a purely algorithmic, minimal, high-tech aesthetic.
No images. No illustrations. No gradients.
Only math, geometry, and motion.

This portfolio should feel hypnotic, intelligent, and engineered, designed for developers who love algorithms and low-level interaction logic.

1. Core Visual Concept: The Magnetic Grid

The entire background is a dense, uniform grid made of:

Short horizontal dashes (—) or

Small dots (.)

Hundreds (or thousands) of elements evenly spaced.

Default state:
All grid elements are perfectly aligned and motionless.

Main content (text sections like Intro, About, Projects, Contact) is rendered on top of the grid, clean and readable.

2. Mouse Interaction – Magnetic Orientation

The mouse cursor acts like a magnet.

On mouse move:

Every nearby dash rotates to point toward the cursor.

Rotation angle is calculated using vector math (atan2).

Influence radius fades smoothly with distance.

The effect should feel:

Fluid

Precise

Physically believable (not playful or cartoony)

3. Click Interaction – Wave Pulse

On mouse click:

Emit a radial impulse from the click point.

Grid elements:

Briefly spin or oscillate

Then gradually return to their original orientation

The wave should feel like:

A force field disturbance

Or a magnetic shockwave

Use easing and decay for a calm, controlled motion.

4. Scroll-Based Transformation – Grid Morphing

When the user scrolls into the “Projects” section:

The grid reorganizes itself

Dashes animate smoothly into:

A logo

Or the project name text

When scrolling away:

The grid dissolves back into its original uniform structure.

The transformation should feel:

Intentional

Mathematical

Almost “self-organizing”

5. Tone & Experience

Overall mood:

High-tech

Minimal

Mesmerizing

Algorithm-first

No bright colors or decoration.

Monochrome or near-monochrome palette.

Motion is the main storytelling tool.

6. Technical Direction

Preferred implementation:

Vanilla JavaScript (for full control)

Or HTML Canvas

Core techniques:

Vector math

atan2 for angle calculation

Distance-based falloff

RequestAnimationFrame loop

Performance should remain smooth even with hundreds of elements.

7. Goal

Create a portfolio that feels like:

“This developer understands systems, math, and precision.”

The site should impress engineers, not designers — through logic and motion alone.

This project was built with [Lovable](https://lovable.dev).

## Build with Lovable

Continue developing this project in the [Lovable editor](https://lovable.dev/projects/f1da6b01-a5c8-42dd-b1b3-f5f079ed1d4b).

- **Ship faster**: describe what you want to build and Lovable handles the code.
- **Stay in sync**: every change made in Lovable is committed straight to this repository.
- **Full ownership**: this code is yours. Push to `main` on GitHub and your changes sync back into Lovable, ready for your next prompt.

## Development

Prefer working locally? You need Node.js and npm — [install with nvm](https://github.com/nvm-sh/nvm#installing-and-updating).

```sh
git clone <this-repository-url>
cd <repository-name>
npm i
npm run dev
```
