# iPhone 15 Pro Black Titanium 6.1" Component

This is a standalone component for displaying the iPhone 15 Pro in Black Titanium (6.1" size).

## Dependencies

Install these packages in your project:

```bash
npm install react react-dom @react-three/fiber @react-three/drei three gsap @gsap/react
```

## Required Assets

1. **3D Model**: Place the `scene.glb` file in your `public/models/` directory
2. **Screen Texture**: Place the black iPhone screen image in your `public/assets/images/` directory as `black.jpg`

## Usage

### Basic Usage

```tsx
import iPhone15ProBlack from './iPhone15ProBlack';

function App() {
  return (
    <div className="w-full">
      <h1>iPhone 15 Pro in Black Titanium</h1>
      <iPhone15ProBlack />
    </div>
  );
}
```

### With Custom Props

```tsx
import iPhone15ProBlack from './iPhone15ProBlack';

function App() {
  return (
    <div className="w-full">
      <iPhone15ProBlack 
        screenTexture="/assets/images/black.jpg"
        className="my-custom-class"
        height="h-[80vh]"
      />
    </div>
  );
}
```

## Features

- ✅ Interactive 3D model (drag to rotate)
- ✅ Black Titanium color applied
- ✅ 6.1" size (small model scale)
- ✅ Professional lighting setup
- ✅ Loading state with spinner
- ✅ Responsive design

## Notes

- The component uses React Three Fiber for 3D rendering
- OrbitControls allow users to rotate the phone by dragging
- The model is preloaded for better performance
- Make sure your Vite/Webpack config can handle `.glb` files


