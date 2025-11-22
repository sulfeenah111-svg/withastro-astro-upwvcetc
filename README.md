// 3D-Website-Starter (React + Vite + Tailwind + React Three Fiber)
// Default export is a single-page React component you can drop into a Vite + React + Tailwind app.
// Instructions (quick):
// 1) Create app: `npm create vite@latest my-3d-site --template react` then `cd my-3d-site`
// 2) Install deps:
//    npm install three @react-three/fiber @react-three/drei framer-motion gsap
//    npm install -D tailwindcss postcss autoprefixer
//    npx tailwindcss init -p
// 3) Add Tailwind to ./src/index.css: @tailwind base; @tailwind components; @tailwind utilities;
// 4) Replace src/App.jsx with the component below. Put your 3D model in public/models/scene.glb
// 5) Run: npm run dev

import React, { Suspense, useRef } from 'react'
import { Canvas, useFrame } from '@react-three/fiber'
import { OrbitControls, Html, useGLTF, ContactShadows, Environment, Float } from '@react-three/drei'

// Basic rotating 3D model wrapper
function Model({ src = '/models/scene.glb' }) {
  const { scene } = useGLTF(src)
  const ref = useRef()
  useFrame((state, delta) => {
    ref.current.rotation.y += delta * 0.25
  })
  return <primitive ref={ref} object={scene} />
}

// Hero component with Canvas scene and overlay content
export default function ThreeDHero({ title = 'MindMint Digital — 3D Web Experience', subtitle = 'Immersive 3D site for modern brands', cta = 'Get a Quote' }) {
  return (
    <div className="min-h-screen bg-gradient-to-b from-slate-900 via-slate-800 to-slate-900 text-white flex items-center justify-center">
      <div className="container mx-auto px-6 lg:px-20 py-20 grid grid-cols-1 lg:grid-cols-2 gap-10 items-center">
        {/* Left column - copy */}
        <div className="space-y-6">
          <h1 className="text-4xl lg:text-6xl font-extrabold leading-tight">{title}</h1>
          <p className="text-lg text-slate-300">{subtitle}. High-performance, SEO-friendly, and striking 3D visuals that keep load times sensible.</p>
          <div className="flex gap-4">
            <a href="#contact" className="inline-block px-6 py-3 bg-white/10 hover:bg-white/20 rounded-2xl backdrop-blur-md">{cta}</a>
            <a href="#demo" className="inline-block px-6 py-3 border border-white/10 rounded-2xl">View Demo</a>
          </div>
          <div className="mt-6 text-sm text-slate-400">Includes: Mobile fallback, accessibility checks, and export-ready assets.</div>
        </div>

        {/* Right column - 3D canvas */}
        <div className="w-full h-96 lg:h-[520px] rounded-2xl overflow-hidden shadow-2xl bg-black/40">
          <Canvas camera={{ position: [0, 0.8, 3], fov: 45 }}>
            <ambientLight intensity={0.6} />
            <directionalLight position={[5, 5, 5]} intensity={1.0} />
            <Suspense fallback={<Html center>Loading 3D...</Html>}>
              <Float speed={1} floatIntensity={0.6} rotationIntensity={0.6}>
                <Model src={'/models/scene.glb'} />
              </Float>
              <Environment preset="city" />
            </Suspense>
            <ContactShadows position={[0, -1.5, 0]} opacity={0.6} blur={2} far={3} />
            <OrbitControls enablePan={false} enableZoom={true} minDistance={1.5} maxDistance={10} />
          </Canvas>
        </div>
      </div>

      {/* Simple contact anchor */}
      <div id="contact" className="fixed bottom-8 right-8">
        <a href="mailto:you@yourdomain.com" className="px-4 py-3 bg-indigo-600 rounded-full shadow-lg">Contact</a>
      </div>
    </div>
  )
}

// Notes & recommended file structure (paste into your project README):
/*
Recommended file structure:

my-3d-site/
├─ public/
│  └─ models/
│     └─ scene.glb        <-- your exported GLB/GLTF optimized
├─ src/
│  ├─ App.jsx            <-- replace with ThreeDHero component
│  ├─ index.css          <-- include Tailwind directives
│  └─ main.jsx
├─ package.json

Dependencies to install:
  three @react-three/fiber @react-three/drei framer-motion gsap
Dev tools:
  tailwindcss postcss autoprefixer

Optimization tips:
- Export models from Blender/3D tool with decimation, Draco compression, and LOD when possible.
- Use glTF or glb. Prefer binary .glb for simplicity.
- Provide a lightweight mobile fallback (static hero image) when device is low-end.
- Use <Suspense> and lazy-loading for heavy assets.

Deployment:
- Build: npm run build
- Host: Vercel or Netlify recommended for fast deployment and automatic TLS.

Legal/licensing when selling:
- Provide source (React project) and a compiled static build.
- Offer different licensing tiers: personal, commercial, exclusive.
- Include clear usage instructions and a README.
*/
