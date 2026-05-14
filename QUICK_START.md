# Quick Start

## Run Locally

Install dependencies:

```bash
npm install
```

Start the development server:

```bash
npm run dev
```

The application will run locally at:

```text
http://localhost:3000
```

---

## Build for Production

```bash
npm run build
```

---

## GitHub Pages Deployment

This repository is configured for automatic deployment using **GitHub Actions** and **GitHub Pages**.

### Enable GitHub Pages

1. Open the repository on GitHub
2. Navigate to:

```text
Settings → Pages
```

3. Under **Build and deployment**, select:

```text
GitHub Actions
```

4. Save the setting

---

## Deployment Workflow

The deployment workflow is located at:

```text
.github/workflows/deploy.yml
```

The configured GitHub Pages base path is:

```yaml
VITE_BASE_PATH: "/dasymetric-gentrification-mapping/"
```

Pushing changes to the `main` branch automatically triggers deployment.

---

## Live Site

```text
https://avan-ramo.github.io/dasymetric-gentrification-mapping/
```

---

## Tech Stack

- Vue 3
- Vite
- Bootstrap 5
- Leaflet
- D3.js
- Turf.js
- GitHub Actions
- GitHub Pages

---

## Additional Documentation

See:

```text
DEPLOYMENT_GUIDE.md
```

for more detailed deployment and troubleshooting instructions.
