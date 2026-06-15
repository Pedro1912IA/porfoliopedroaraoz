# Design System Document: Posfuturismo High-Impact Editorial

## 1. Overview & Creative North Star: "The Digital Architect"
The Creative North Star for this design system is **"The Digital Architect."** This isn't just a portfolio; it is a structural manifestation of precision and ethereal futurism. We are moving away from the "template" look by embracing a high-contrast, editorial layout that feels like a premium physical monograph translated into a digital space. 

The aesthetic is defined by **Posfuturismo**: a blend of stark, high-contrast brutalism and soft, hyper-technological glassmorphism. By utilizing extreme typographic scales and intentional asymmetry, we create a rhythmic flow that guides the eye through a series of "exhibits" rather than standard website sections.

---

## 2. Colors: High-Contrast Ethereality
This system relies on a binary foundation of absolute black and white, softened only by the "ethereal blue" of the neural network motifs.

*   **Primary (#000000):** Used for maximum impact. Headlines, primary actions, and structural anchors.
*   **Surface & Background (#ffffff / #f9f9f9):** The canvas. It must remain expansive to allow the "Posfuturismo" elements to breathe.
*   **Tertiary/Accents (#eaf6ff):** The "Ethereal Blue." This is reserved for glassmorphism highlights, neural connectors, and soft glow effects.

### The "No-Line" Rule
**Strict Prohibition:** Do not use 1px solid borders to define sections. 
Boundaries must be created through:
1.  **Background Shifts:** Transitioning from `surface` to `surface-container-low` (#f3f3f4).
2.  **Negative Space:** Using aggressive vertical padding to signal a new context.
3.  **Tonal Transitions:** Moving from a pure white section to a subtly tinted `secondary-container` (#cad6df) section.

### Glass & Gradient Implementation
To achieve the "High-Impact" feel, floating elements (modals, sticky navs, or hover cards) must use **Glassmorphism**.
*   **Recipe:** Background: `rgba(255, 255, 255, 0.6)` + `backdrop-filter: blur(20px)`.
*   **Signature Texture:** Use a linear gradient for large-scale backgrounds or neural network paths, transitioning from `primary` (#000000) to `primary-container` (#3b3b3b) at a 45-degree angle to create depth without sacrificing the minimalist ethos.

---

## 3. Typography: The Editorial Scale
We use a dual-weight strategy to create a sense of professional authority and futuristic lightness.

*   **Display & Headlines (Space Grotesk / Roboto Bold):** These are your "Structural Beams." Use `display-lg` (3.5rem) for hero statements. High contrast is key—black text on a white field with tight letter spacing (-0.02em).
*   **Body (Inter / Roboto Light):** These are your "Oxygen." Use `body-lg` (1rem) with generous line-height (1.6) to ensure the ultra-clean aesthetic remains readable and sophisticated.
*   **Labels (Inter / Roboto Bold):** Small, all-caps snippets used for metadata or section tags (e.g., "01 / ARCHIVE") to reinforce the architectural feel.

---

## 4. Elevation & Depth: Tonal Layering
In a "zero-border" environment, depth is communicative. We do not use traditional shadows; we use **Tonal Stacking**.

*   **The Layering Principle:** Place a `surface-container-lowest` (#ffffff) card atop a `surface-container` (#eeeeee) background. The 2-3% difference in value creates a "soft lift" that feels premium and intentional.
*   **Ambient Shadows:** If an element must float (like a "Project Details" modal), use an ultra-diffused shadow: `box-shadow: 0 20px 50px rgba(0, 0, 0, 0.04)`. It should feel like a cloud, not a drop-shadow.
*   **The Ghost Border:** For interactive elements that require definition (like input fields), use the `outline-variant` (#c6c6c6) at **15% opacity**. It should be felt rather than seen.
*   **Neural Connectors:** Use thin, vector lines (0.5pt) in `secondary-fixed-dim` (#a1adb5) to connect disparate pieces of content, mimicking a neural network.

---

## 5. Components: The Posfuturismo Set

### Buttons
*   **Primary:** Solid `primary` (#000000) background, `on-primary` (#e2e2e2) text. Hard 0px corners. Hover state: slight opacity shift to 85%.
*   **Secondary (Glass):** `surface_container_lowest` at 40% opacity with a `backdrop-blur`. No border.
*   **Tertiary:** Text only, Roboto Bold, with a 2px underline that appears on hover.

### Cards & Projects
*   **Constraint:** Zero borders. Zero dividers.
*   **Separation:** Use `surface-container-low` (#f3f3f4) as a base for project tiles. 
*   **Interaction:** On hover, the tile should transition to `surface-container-highest` (#e2e2e2) and the neural line connectors pointing to it should increase in opacity from 20% to 100%.

### Input Fields
*   **Style:** Minimalist underline only. Use `outline` (#777777) at 20% opacity for the default state. Upon focus, the underline becomes `primary` (#000000) at 100%.

### Additional Component: The "Fluid Progress"
*   **Concept:** Since this is a one-page portfolio, use a vertical neural-line on the left margin. As the user scrolls, a "pulse" of `secondary` (#546067) travels down the line, connecting the different nodes (sections).

---

## 6. Do’s and Don’ts

### Do:
*   **Embrace Asymmetry:** Place a large `display-lg` title on the left and a small `body-md` paragraph on the far right. The white space between them is a design element.
*   **Use Massive Scale:** Don't be afraid to make a title so large it bleeds off the edge of the viewport.
*   **Layer with Purpose:** Use Glassmorphism only when content needs to sit *over* another element (e.g., a sticky navigation).

### Don't:
*   **No Rounded Corners:** This system uses a `0px` radius scale. Everything is sharp, architectural, and precise.
*   **No Divider Lines:** Never use `<hr>` or border-bottom to separate content. Use a 160px vertical spacer instead.
*   **No Standard Grays:** Use the provided tokens like `surface-variant` or `secondary-container` to maintain the ethereal, blue-tinted depth rather than generic neutral grays.