# Handoff: Three.js Portfolio — Asset Path Fixes

**Generated**: 2026-05-08
**Branch**: main
**Status**: In Progress

## Goal

Fix broken 3D model/asset loading errors in a Three.js + React Three Fiber portfolio project, and ensure the Hero section is responsive across all screen sizes.

## Completed

- [x] Fixed `Developer.jsx` — updated all model paths from `/models/animations/` to `/models/human/` (files were moved)
- [x] Fixed `Developer.jsx` — updated `useGLTF.preload` path from `/models/animations/developer.glb` to `/models/human/developer.glb`
- [x] Fixed `Target.jsx` — replaced dead external Supabase URL with local `/models/target-stand/scene.gltf`
- [x] User added `public/models/target-stand/` folder with `scene.gltf`, `scene.bin`, and `textures/`

## Not Yet Done

- [ ] Hero section responsiveness for large screens (≥1440px, ≥1920px) — user reverted changes, needs revisiting with correct values tuned visually

## Failed Approaches (Don't Repeat These)

**Hero responsiveness — first attempt (reverted by user):**
- Added `isLarge` (≥1440px) and `isXLarge` (≥1920px) breakpoints in `Hero.jsx`
- Passed them to `calculateSizes` and updated positions/scales
- Moved camera closer (`z=25` / `z=22`) for large screens
- User reverted — likely the values weren't visually correct, not the approach itself

**Target.jsx geometry replacement (reverted by user):**
- Replaced `useGLTF` with procedural Three.js primitives (cylinders/discs for a target stand)
- User reverted — preferred to use the real GLTF model once the file was available

## Key Decisions

| Decision | Rationale |
|----------|-----------|
| Use `/models/target-stand/scene.gltf` (not `model.gltf`) | Downloaded file is named `scene.gltf`, not `model.gltf` as the original Supabase URL suggested |
| Keep animation files under `/models/human/` | Files were moved there by the user; all paths updated to match |

## Current State

**Working**:
- `Developer.jsx` loads `developer.glb` + all 4 FBX animations from `/models/human/`
- `Target.jsx` loads from local `/models/target-stand/scene.gltf`
- All other models (`hacker-room.glb`, `computer.glb`, `react.glb`, `cube.glb`) load correctly from `/models/`

**Broken / Pending**:
- Hero section may still look off on large screens (≥1440px) — the user reverted the fix, so the original desktop-only breakpoints are back in place

**Uncommitted Changes**:
- `src/components/Developer.jsx` — path fix (`/models/animations/` → `/models/human/`)
- `src/components/Target.jsx` — replaced Supabase URL with local path
- `public/models/target-stand/` — new folder with GLTF model (untracked)
- `package-lock.json` — minor update

## Files to Know

| File | Why It Matters |
|------|----------------|
| `src/components/Developer.jsx` | Loads `developer.glb` + 4 FBX animations; paths must match `public/models/human/` |
| `src/components/Target.jsx` | Loads target stand GLTF; was pointing to dead external URL, now local |
| `src/constants/index.js` | Contains `calculateSizes()` — controls all 3D object positions/scales per breakpoint |
| `src/sections/Hero.jsx` | Uses `useMediaQuery` breakpoints + `calculateSizes`; passes sizes to all 3D components |
| `public/models/target-stand/scene.gltf` | Local target stand model (with `scene.bin` + `textures/`) |

## Code Context

**`calculateSizes` signature** (`src/constants/index.js:249`):
```js
export const calculateSizes = (isSmall, isMobile, isTablet) => {
  return {
    deskScale: isSmall ? 0.05 : isMobile ? 0.06 : 0.065,
    deskPosition: isMobile ? [0.5, -4.5, 0] : [0.25, -5.5, 0],
    cubePosition: isSmall ? [4, -5, 0] : isMobile ? [5, -5, 0] : isTablet ? [5, -5, 0] : [9, -5.5, 0],
    reactLogoPosition: isSmall ? [3, 4, 0] : isMobile ? [5, 4, 0] : isTablet ? [5, 4, 0] : [12, 3, 0],
    ringPosition: isSmall ? [-5, 7, 0] : isMobile ? [-10, 10, 0] : isTablet ? [-12, 10, 0] : [-24, 10, 0],
    targetPosition: isSmall ? [-5, -10, -10] : isMobile ? [-9, -10, -10] : isTablet ? [-11, -7, -10] : [-13, -13, -10],
  };
};
```

**`Hero.jsx` breakpoints** (`src/sections/Hero.jsx`):
```jsx
const isSmall = useMediaQuery({ maxWidth: 440 });
const isMobile = useMediaQuery({ maxWidth: 768 });
const isTablet = useMediaQuery({ minWidth: 768, maxWidth: 1024 });
// No large/xlarge breakpoints currently — desktop fallback applies for >1024px
```

**Camera** (`src/sections/Hero.jsx`):
```jsx
<PerspectiveCamera makeDefault position={[0, 0, 30]} />
```

## Resume Instructions

1. Run `npm run dev` and open `http://localhost:5173`
2. Verify Hero section loads without console errors (Target, Developer, HackerRoom all visible)
3. To fix large screen responsiveness:
   - Add `isLarge` / `isXLarge` to `Hero.jsx` breakpoints
   - Extend `calculateSizes` signature and add large-screen values
   - Tune values visually at 1440px and 1920px — the positions need visual validation, not just math
   - Move camera closer on large screens (try `z=25` at 1440px, `z=22` at 1920px)

## Warnings

- `public/models/human/` — the folder was previously named `animations/`; any cached preloads or old references to `/models/animations/` will 404
- `Target.jsx` uses `scene.gltf` not `model.gltf` — do not rename the file
- `desk.glb` exists in `public/models/` but is not referenced anywhere in code — likely unused
- User preference: **always ask before keeping changes** — they reverted both the geometry fallback and the large-screen responsive fix; confirm values visually before finalizing
