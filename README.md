# GridVille

A chill, lightweight **low-poly isometric 3D city builder** playable directly in your browser. Lay down roads, hook up the power grid, zone residential and commercial districts, and watch your little metropolis come to life—powered by **Three.js** and **Vite**.

<p>
  <a href="https://KuroiAkuma19.github.io/GridVille/">
    <img src="https://img.shields.io/badge/Live%20Demo-GitHub%20Pages-222222?style=flat-square&logo=githubpages&logoColor=white" alt="Live Demo" />
  </a>
  <img src="https://img.shields.io/badge/Three.js-0.155-000000?style=flat-square&logo=three.js&logoColor=white" alt="Three.js" />
  <img src="https://img.shields.io/badge/Vite-4-646CFF?style=flat-square&logo=vite&logoColor=white" alt="Vite 4" />
  <img src="https://img.shields.io/badge/License-MIT-blue?style=flat-square" alt="MIT License" />
</p>

**Play Live:** [kuroiakuma19.github.io/GridVille](https://KuroiAkuma19.github.io/GridVille/)

---

## Features

- **Isometric 3D Engine:** Clean low-poly visuals and fluid camera controls rendered with Three.js.
- **Dynamic City Simulation:** Power plants feed your grid, citizens move into residential zones, and commercial zones grow based on proximity and power.
- **Mayor Progression System:** Complete Mayor Tasks to earn XP, level up, and unlock new building types.
- **Portable Save System:** Export your city as a `.json` save file and re-import it anywhere—no account required.
- **Performance Optimized:** Shared material instancing and efficient raycasting keep gameplay smooth even on lower-end hardware.

---

## Tech Stack

- **[Three.js](https://threejs.org/)** (`^0.155.0`) — 3D WebGL rendering engine
- **[Vite](https://vite.dev/)** (`^4.4.5`) — Build tool and dev server
- **Vanilla HTML / CSS / JavaScript** — Zero heavy UI frameworks
- **GitHub Pages** (`gh-pages`) — Static hosting

---

## Getting Started

### Prerequisites
- [Node.js](https://nodejs.org/) v18+
- npm

### Run Locally

```bash
git clone https://github.com/KuroiAkuma19/GridVille.git
cd GridVille

npm install
npm run dev
```

Open `http://127.0.0.1:3000` (or the URL printed in your terminal).

### Available Scripts

| Command | Description |
| :--- | :--- |
| `npm run dev` | Start the Vite dev server on `127.0.0.1:3000` |
| `npm run build` | Build the production bundle into `dist/` |
| `npm run preview` | Preview the production build locally |
| `npm run deploy` | Build (`predeploy`) and deploy `dist/` to GitHub Pages |

---

## Deployment (GitHub Pages)

1. Push to GitHub and open **Settings → Pages**.
2. Under **Build and deployment**, select **GitHub Actions** (or run `npm run deploy` using `gh-pages`).
3. Your static Vite build deploys directly to GitHub Pages.

---

## Credits & License

- *Inspired by original SimCity Three.js concepts.*
- Licensed under the [MIT License](LICENSE).

## Author

**Arnold Wilson Fernandes** ([@KuroiAkuma19](https://github.com/KuroiAkuma19))
