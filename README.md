# Sales Dashboard

A React dashboard prototype for exploring sales and regional metrics. The interface combines charts, summary cards, a map, and draggable dashboard panels.

## Features

- Sales metrics and charts rendered with Recharts.
- Interactive geographic view built with React Leaflet.
- Draggable dashboard panels for arranging the workspace.
- Sample data bundled in the frontend; the project does not currently connect to a backend.

## Tech stack

- React and Vite
- Recharts
- React Leaflet and Leaflet

## Run locally

Requires Node.js and npm.

```bash
npm install
npm run dev
```

Open the local URL printed by Vite. To create and preview a production build:

```bash
npm run build
npm run preview
```

The charts and map currently use frontend sample data. Replace or connect the data source before using the dashboard for real sales reporting.
