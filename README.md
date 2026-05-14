# Dasymetric Gentrification Mapping

Interactive geospatial visualization system for analyzing gentrification patterns in Highland Park, Los Angeles using parcel-level zoning, tract-level displacement typologies, and commercial building price data.

## Live Demo

```text
https://avan-ramo.github.io/dasymetric-gentrification-mapping/
```

## Overview

This project applies a dasymetric mapping approach to refine coarse census tract-level gentrification typologies into a finer parcel-level visualization. The system integrates residential zoning polygons, gentrification tract classifications, and commercial building footprints with Yelp-derived price indicators.

Originally developed as a collaborative USC DSCI 554 research project, this repository contains a cleaned public version for continued development and portfolio presentation.

## Research Paper

See:

```text
research_paper.pdf
```

## Tech Stack

- Vue 3
- Vite
- Bootstrap 5.3.3
- Leaflet
- D3.js
- Turf.js
- GitHub Actions
- GitHub Pages

## Features

- Interactive multi-layer map of Highland Park
- Residential zoning layer with gentrification-based color gradients
- Census tract boundary overlays
- Commercial building footprints colored by price level
- Layer controls and legends
- Interactive popups with feature-level details
- Client-side geospatial processing with Turf.js

## Installation

```bash
npm install
```

## Development

```bash
npm run dev
```

Runs locally at:

```text
http://localhost:3000
```

## Build

```bash
npm run build
```

## Deployment

This project is deployed using GitHub Actions and GitHub Pages.

See:

```text
DEPLOYMENT_GUIDE.md
```

## Project Structure

```text
dasymetric-gentrification-mapping/
├── src/
│   ├── components/
│   │   ├── GentrificationMap.vue
│   │   ├── ZoningLayer.vue
│   │   ├── GentrificationTractsLayer.vue
│   │   ├── BuildingsWithPricesLayer.vue
│   │   └── Legend.vue
│   └── App.vue
├── public/
├── scripts/
├── .github/workflows/
│   └── deploy.yml
├── research_paper.pdf
├── package.json
├── vite.config.js
└── README.md
```

## Authors

Originally developed by Omar Nava, Xintong Liu, Chi-Fang Cheng, and YuanYuan Xue at the University of Southern California.

## License

MIT License
