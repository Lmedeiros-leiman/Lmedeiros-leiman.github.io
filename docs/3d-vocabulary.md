# 3D and motion vocabulary

Words for describing fancy interactive sites, so an idea in your head becomes something a builder can make. Use them in briefs. When no word fits, describe what happens on screen instead (see "Describe it as a scene" at the end); that always works.

## The building blocks

| Word | What it means | Say it like |
|---|---|---|
| **WebGL / WebGPU** | The browser features that draw 3D. WebGPU is the newer, faster one; WebGL works everywhere. | "Render with WebGL, use WebGPU where available." |
| **Three.js** | The standard JavaScript library for 3D on the web. Most fancy sites use it. | "Build the scene in Three.js." |
| **React Three Fiber (R3F)** / **Threlte** | Three.js written as React or Svelte components. In Astro these run as an *island* (a component that loads its own JavaScript). | "Make the 3D scene a client-only island." |
| **Scene** | Everything in the 3D world: objects, lights, camera. | |
| **Mesh / model** | A 3D object. Models usually come as **glTF / GLB** files, made in Blender or bought. | "Load the laptop model as a compressed GLB." |
| **Material** | How a surface looks: matte, glossy, glass, metal. **PBR** materials look physically real. | "Frosted glass material on the cards." |
| **Texture** | An image wrapped onto a surface. | |
| **HDRI / environment map** | A 360° photo that lights the scene and shows in reflections. Cheap way to make things look real. | "Studio HDRI lighting, soft reflections." |
| **Shader** | A small program that runs on the graphics card and decides each pixel's colour. Used for effects no model can give: liquid, noise, distortion. | "Background is a slow animated gradient shader." |
| **Particles** | Thousands of small points moving together: dust, stars, a cloud that forms a shape. | "Particles assemble into my logo on load." |
| **Post-processing** | Filters on the finished frame: **bloom** (glow), **depth of field** (blur outside focus), **chromatic aberration** (colour fringe), **film grain**, **vignette**. | "Subtle bloom on the bright parts, light grain." |
| **Spline** | A visual tool for making 3D scenes without code, exported to the web. Quick for simple scenes, heavy for complex ones. | |

## How things move

| Word | What it means |
|---|---|
| **Scroll-driven animation** (scrollytelling) | Scrolling plays the animation forward and back instead of moving the page. |
| **Pinned section** | A section stays fixed on screen while you scroll through its animation, then lets go. |
| **Parallax** | Layers move at different speeds when you scroll or move the mouse, giving depth. |
| **Camera path / fly-through** | The camera travels along a set route through the scene as you scroll. |
| **Orbit controls** | The visitor drags to rotate around an object. |
| **Hover tilt** | A card or object leans toward the mouse. |
| **Magnetic button** | A button that pulls slightly toward the cursor when it comes near. |
| **Custom cursor** | The pointer is replaced by a shape that reacts to what it is over. |
| **Easing** | How a motion speeds up and slows down. "Ease-out" starts fast and settles; "spring" overshoots a little and bounces back. |
| **Smooth scroll** | Scrolling glides with momentum instead of jumping. Usually the **Lenis** library. |
| **Page transitions** | An animation between pages instead of a hard cut. Astro has **view transitions** built in. |
| **Text reveal / split text** | Headlines appear letter by letter or line by line. |
| **Morph** | One shape smoothly turns into another. |
| **GSAP / ScrollTrigger** | The most used animation library, and its plugin that ties animation to scrolling. |

## Words for the feel

Reference sites usually come from **Awwwards**, **The FWA** and **Godly**; naming one and saying what you like about it beats any adjective.

- **Minimal / editorial**: lots of space, big type, motion only on small details.
- **Immersive**: the 3D scene fills the screen and the content sits inside it.
- **Brutalist**: raw, loud, grid-breaking, on purpose.
- **Glassmorphism**: frosted translucent panels over a colourful background.
- **Bento grid**: content in a grid of rounded tiles of different sizes.
- **Dark-mode neon / cyber**: dark background, glowing accents.
- **Low-poly / toon shading**: simple faceted shapes or cartoon-style lighting.

## What makes it cost more

Tell the builder where the limits are. These are the knobs:

- **Performance budget**: how heavy the page may be. A sensible default: the page is readable in under 2 seconds on a mid-range phone, and the 3D loads after that, under ~3 MB in total.
- **Lazy loading**: the 3D only downloads when the visitor reaches it or clicks to open it.
- **Fallback**: what shows when 3D can't run (old phone, JavaScript off): usually a still image or short video of the scene.
- **Reduced motion**: visitors who set "reduce motion" in their system get no big movement, just fades or the still image.
- **Model compression**: **Draco** or **Meshopt** shrink models; **KTX2** shrinks textures.

## Describe it as a scene

When the words above don't fit, write each moment like a film storyboard. Four lines per moment:

1. **Start**: what is on screen before the visitor does anything.
2. **Action**: what the visitor does (scrolls, hovers, clicks, drags).
3. **Change**: what moves, appears or changes, and how fast.
4. **End**: where it settles.

Then say what happens on a phone and with reduced motion. Example:

> Start: a dark screen with my name in large white type; behind it, a slowly turning wireframe laptop.
> Action: the visitor scrolls down.
> Change: the camera flies into the laptop screen over about one screen of scrolling; the screen fills with my first project's screenshot.
> End: the project card sits in the middle of the page with its title and link.
> Phone: no fly-in; the laptop is a still image above the card.
> Reduced motion: same as phone.

Screenshots or short clips of sites you like, with one line each on *what exactly* you like ("the way the text slides up", "the colours", "how the camera moves"), help more than anything else. Put them in `briefs/references/`.
