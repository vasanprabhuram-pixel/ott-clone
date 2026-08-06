# Reelist

A responsive OTT streaming platform demo, inspired by popular streaming services.

## Stack

- **React 18** — component-driven UI
- **Vite** — dev server & build tooling
- **React Router v6** — client-side routing, including route-level code splitting
- **Plain CSS** — custom design system via CSS variables (no framework)

## Features

- Reusable UI components: `Navbar`, `Hero`, `MovieCard`, `MovieRow`, `Loader`
- Client-side routing across Home, Browse, and Movie Details pages
- Movie catalog is entirely data-driven from `src/data/movies.json` — swap in a real API response with the same shape and the UI updates automatically
- Search + genre filtering on the Browse page, synced to the URL via `useSearchParams`
- Performance:
  - Route-level lazy loading with `React.lazy` + `Suspense` (each page ships as its own chunk)
  - Poster/backdrop images use native `loading="lazy"`
- Fully responsive: horizontal-scroll rows and hero collapse gracefully down to mobile widths

## Getting started

```bash
npm install
npm run dev
```

Then open the printed local URL (typically `http://localhost:5173`).

## Build

```bash
npm run build
npm run preview
```

## Project structure

```
src/
├── data/movies.json        # mock catalog — swap for a real API call
├── components/
│   ├── Navbar.jsx
│   ├── Hero.jsx
│   ├── MovieCard.jsx
│   ├── MovieRow.jsx
│   └── Loader.jsx
├── pages/
│   ├── Home.jsx
│   ├── Browse.jsx
│   └── MovieDetails.jsx
├── styles/                 # one CSS file per component/page
├── App.jsx                 # shell layout (Navbar + Outlet)
└── main.jsx                # router setup with lazy-loaded routes
```

## Swapping in real data

Replace the contents of `src/data/movies.json` with your API response (or fetch it at
runtime inside `Home.jsx` / `Browse.jsx` with `useEffect`), keeping the same field
names (`id`, `title`, `genres`, `poster`, `backdrop`, `synopsis`, etc.), and every
component will render it without further changes.
