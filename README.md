# Anant Varma — Portfolio

Personal portfolio site for Anant Varma, an AI/ML engineer with a cybersecurity background. It presents experience, projects, patents, publications and contact details over an interactive 3D scene.

## Stack

- React 19 and Vite
- Three.js via React Three Fiber, Drei and postprocessing
- GSAP and Lenis for scroll animation

## Run locally

```bash
npm install
npm run dev      # start the dev server
npm run build    # production build into dist/
npm run preview  # serve the production build
```

## Layout

- `src/Scene.jsx` — the 3D background scene
- `src/Overlay.jsx` — page content (summary, skills, experience, projects, patents, contact)
- `src/App.jsx` — wires the scene, overlay and scroll animation together
- `public/resume.pdf` — the downloadable resume
