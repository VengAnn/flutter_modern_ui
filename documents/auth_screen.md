# UI Spec & Prompt: CosmoGo Authentication Screen

This document specifies the design, layout, styling, and interactivity for the glassmorphic `AuthScreen` widget in Flutter. It is designed to be fed into any AI code generator to recreate or customize this screen.

---

## 1. Visual & Design Tokens
* **Theme**: Glassmorphism Space Interface
* **Background**: Matching cosmic starry background (reusing the gradient and custom star painter from the splash screen).
* **Glassmorphic Card**:
  * Max Width: $400\text{px}$ (optimized for mobile and web screens).
  * Transparency: `white.withOpacity(0.08)`.
  * Border: Solid border with `white.withOpacity(0.2)`, width $1.5\text{px}$.
  * Shadow: Drop shadow (`Colors.black.withOpacity(0.25)`, blur $30\text{px}$, vertical offset $15\text{px}$).
  * Corner Radius: $30\text{px}$.
* **Interactive Elements**:
  * Tabs: Custom Capsule design. Unselected states use subtle white-opacities; selected states are styled with a vibrant cosmic purple-to-pink gradient overlay.
  * Input Fields: Capsule style, `white.withOpacity(0.05)` background, glowing neon pink prefix icon (`#EC38BC`), and border outline at `white.withOpacity(0.15)`.

---

## 2. Layout Structure
```text
Scaffold
  └── Stack
        ├── Container (Gradient Background)
        ├── CustomPaint (SpaceStarsPainter)
        ├── Positioned (Ambient Glow Circle)
        └── Center (Main Content)
              └── SingleChildScrollView
                    └── Container (Glassmorphic Outer Card)
                          └── Column
                                ├── Text (COSMO GO Glowing Brand Title)
                                ├── Text (Subtitle Descriptor)
                                ├── SizedBox (Spacing)
                                ├── Container (Custom Tab Bar)
                                ├── SizedBox (Spacing)
                                └── TabBarView (Tabs Container)
                                      ├── Tab 1: SIGN IN Form (Column)
                                      │     ├── TextField (Email)
                                      │     ├── TextField (Password + Hide/Show Toggle)
                                      │     ├── Text (Forgot Password Button)
                                      │     └── InkWell (Enter Orbit Button)
                                      └── Tab 2: REGISTER Form (Column)
                                            ├── TextField (Name)
                                            ├── TextField (Email)
                                            ├── TextField (Password)
                                            └── InkWell (Create Account Button)
```

---

## 3. Micro-interactions & Logic
* **Tab Switch**: Swipe or tap to smoothly animate between the Sign In and Register views within the fixed card.
* **Input Hover/Focus**: Pure design uses static styling, but can support text input cursors matched to the neon pink color scheme.
* **Hide/Show Password**: Tapping the suffix eye icon alternates the state of `obscureText` dynamically with immediate UI state update.
* **Action Buttons**: Tap triggers a tactile tap ripple effect and prints mock validation/welcome popups (SnackBars).

---

## 4. Re-generation Prompt for AI
> "Create a glassmorphic login and signup interface in Flutter. Set it over a dark space gradient background dotted with custom stars. The main interface should be an elevated glassmorphic card (maximum width 400) featuring a brand title 'COSMO GO' and a capsule tab bar at the top containing 'SIGN IN' and 'REGISTER'. The active tab must show a custom purple-to-pink gradient capsule indicator. In the Sign In tab, implement an email field, a password field with a toggle visibility button, and a gradient button labeled 'ENTER ORBIT'. In the Register tab, display fields for name, email, and password, followed by a gradient button labeled 'CREATE ACCOUNT'. All text inputs must look cosmic, with dark glassmorphic styling, subtle borders, and neon pink icons."
