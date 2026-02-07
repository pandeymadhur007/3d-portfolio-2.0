# 3D PORTFOLIO WEBSITE

Modern, cinematic 3D portfolio with scroll-based camera movement.

## TECH STACK

- Vite
- React
- Three.js
- @react-three/fiber
- @react-three/drei
- GSAP ScrollTrigger
- Tailwind CSS

## INSTALLATION

```bash
npm install
```

## RUN DEVELOPMENT SERVER

```bash
npm run dev
```

Opens at http://localhost:3000

## BUILD FOR PRODUCTION

```bash
npm run build
```

## PREVIEW PRODUCTION BUILD

```bash
npm run preview
```

## FOLDER STRUCTURE

```
3d-portfolio/
├── src/
│   ├── components/
│   │   ├── Experience.jsx
│   │   ├── Scene.jsx
│   │   ├── CameraController.jsx
│   │   ├── MouseParallax.jsx
│   │   ├── SectionPlane.jsx
│   │   └── Tunnel.jsx
│   ├── App.jsx
│   ├── main.jsx
│   └── index.css
├── index.html
├── package.json
├── vite.config.js
├── tailwind.config.js
└── postcss.config.js
```

## FEATURES

- Fullscreen WebGL canvas with Three.js
- Scroll-triggered camera movement through 3D space
- Cinematic lighting with shadows
- Mouse parallax effects
- Floating geometric shapes with glass material
- Animated tunnel environment
- Responsive design
- 60fps target performance

## CUSTOMIZATION

Edit content in `src/App.jsx`
Modify 3D scene in `src/components/Scene.jsx`
Adjust camera behavior in `src/components/CameraController.jsx`
Change tunnel in `src/components/Tunnel.jsx`
