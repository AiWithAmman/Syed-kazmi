<div align="center">

# ✦ Syed Kazmi ✦

### My name, made of 90,000 particles.

**[syed-kazmi.vercel.app](https://syed-kazmi.vercel.app)**

![three.js](https://img.shields.io/badge/three.js-r160-000?style=for-the-badge&logo=threedotjs&logoColor=white)
![WebGL](https://img.shields.io/badge/WebGL-GLSL_shaders-990000?style=for-the-badge&logo=webgl&logoColor=white)
![No build](https://img.shields.io/badge/build_step-none-9ec9ff?style=for-the-badge)
![Vercel](https://img.shields.io/badge/hosted_on-Vercel-000?style=for-the-badge&logo=vercel&logoColor=white)

</div>

---

## What it is

My portfolio, built as one HTML file. Your scroll drives a cloud of glowing particles: they spell my name, then break apart and rebuild into a new shape for each section. Move your cursor and they scatter around it.

| Section | The particles become |
|---|---|
| Name | `SYED KAZMI` |
| About | `{ }` — code braces |
| Work | a browser window |
| Experience | stacked layers |
| Skills | a slowly turning sphere |
| Contact | `LET'S TALK` |

## How it works

- **Every particle knows all six shapes.** Each one stores six target positions as vertex attributes, and the GPU blends between them in a custom vertex shader. No per-frame JavaScript math on the particles.
- **Staggered morphs.** Each particle has its own random delay and a flight path that swirls out mid-transition, so shapes dissolve and reform instead of sliding.
- **Text from pixels.** Letter shapes come from drawing text on a hidden canvas and sampling its filled pixels.
- **Cinematic post-processing.** HDR render, Unreal bloom, slight chromatic aberration, vignette and film grain.
- **Cursor physics.** The mouse is projected into 3D and pushes nearby particles away, making them glow brighter.
- **Kind to every device.** Half the particles on phones and low-core machines, and motion calms down when the system asks for reduced motion.

## Run it

```bash
git clone https://github.com/AiWithAmman/Syed-kazmi
cd Syed-kazmi
python3 -m http.server 8000   # then open localhost:8000
```

No install and no build. three.js loads from a CDN through an import map.

## About me

Computer Science student (Software Engineering) at **Texas A&M University at Galveston**. SQL database TA, pre-calc tutor, calculus (MATH 151) course support tutor from Jan 2027, and builder of things like [KMNO4 AI Assistant](https://github.com/AiWithAmman) (1,390+ installs, 5.0 rating).

<div align="center">

**[LinkedIn](https://linkedin.com/in/syedkazmi-f1)** · **[GitHub](https://github.com/AiWithAmman)** · **[Live site](https://syed-kazmi.vercel.app)**

</div>
