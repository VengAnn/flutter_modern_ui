# UI Spec & Prompt: CosmoGo Splash Screen

This document specifies the design, layout, animations, and implementation structure for the `SplashScreen` widget in Flutter. It is designed to be fed into any AI code generator to recreate or customize this screen.

---

## 1. Visual & Design Tokens
* **Theme**: Cyberpunk Space / Cosmic Dark
* **Background**: Linear Gradient
  * Start: `Alignment.topLeft` -> `#03001e` (Deep Space Dark)
  * Stop 2: `#7303c0` (Cosmic Purple)
  * Stop 3: `#ec38bc` (Nebula Pink)
  * End: `Alignment.bottomRight` -> `#fdeff9` (Bright Nebula White)
* **Effects**: 
  * Randomly generated background star field using `CustomPainter` with varying opacities and sizes ($0.5$ to $1.5\text{px}$).
  * Blur Glow: Large blurred decorative container overlays (`#EC38BC` at 20% opacity and `#7303C0` at 13% opacity).
  * Glassmorphism: Semi-transparent backdrop panels (`white.withOpacity(0.2)` to `white.withOpacity(0.05)`) with white borders and drop shadows.

---

## 2. Layout Structure
```text
Scaffold
  └── Stack
        ├── Container (Gradient Background)
        ├── CustomPaint (SpaceStarsPainter)
        ├── Positioned (Ambient Glow Circle 1)
        ├── Positioned (Ambient Glow Circle 2)
        └── Center (Main Content Column)
              ├── ScaleTransition (Planet Logo Stack)
              │     ├── Container (Pulsing Glow Outer Ring)
              │     ├── Container (Radial Gradient Planet)
              │     └── Transform.rotate (Orbiting Ring Ellipse)
              ├── SizedBox (Spacing)
              ├── FadeTransition (Title Text & Subtitle Text)
              ├── SizedBox (Spacing)
              └── FadeTransition (CircularProgressIndicator)
```

---

## 3. Motion & Animation Specs
* **Animation Controller**: $2500\text{ms}$ duration.
* **Logo Scale**: Elastic enter animation (`Curves.elasticOut`), scaling from $0.5$ to $1.0$.
* **Logo Glow Pulsing**: Synchronized infinite or scale-linked breathing effect mapping opacity and size from $0.8$ to $1.2$.
* **Text Fade**: Smooth opacity entrance starting at 40% of the timeline (`Interval(0.4, 1.0, curve: Curves.easeIn)`).
* **Automatic Navigation**: Adds a status listener to the Animation Controller. Once the animation reaches `completed` state, it delays for $600\text{ms}$ and performs `Navigator.pushReplacement` to route to the `AuthScreen`.

---

## 4. Re-generation Prompt for AI
> "Create a premium, high-fidelity cosmic-themed Splash Screen in Flutter without using external packages. Use a LinearGradient space background with deep dark blues, purple, and neon pink colors. Add a custom star painter in the background that draws 80 stars of random opacity and size. Center a custom animated planet logo consisting of a radial-gradient sphere and a diagonal orbiting ring. Ensure the planet scales in with an elastic curve, and have a glowing neon halo pulse around it. Below the logo, display the title 'COSMO GO' with a neon pink drop shadow, and a glowing neon pink loading spinner. Once the entry animation completes, automatically navigate (with a 600ms delay) to the next page using pushReplacement."

